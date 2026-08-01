# 密钥管理 (HSM/MPC/SSS)

## 技术背景

在 Web3 中，**私钥 = 资产所有权**。谁控制了私钥，谁就控制了对应地址的全部资产。这是一个极端的「Your keys, your crypto. Not your keys, not your crypto.」模型。

对于个人用户，丢失助记词等于永久丢失资产。对于协议方，私钥泄露意味着数亿美元被盗（如 Ronin Bridge $624M：5/9 验证者私钥被入侵）。密钥管理不是「最佳实践」，而是**生存问题**。

HSM（硬件安全模块）、MPC（多方计算）、SSS（Shamir 秘密共享）是密钥管理的三大支柱。实际生产系统通常组合使用。

## 解决的痛点

| 痛点 | 传统私钥管理 | 企业级方案 |
|------|------------|-----------|
| 单点泄露 | 一份私钥 = 全丢 | HSM 不可导出 / MPC 分片 |
| 内部人员作恶 | 一人可签名 | M-of-N 门限 |
| 私钥备份 | 写纸上/加密文件 | SSS 分发给多人 |
| 灾难恢复 | 依赖一人记忆/安全 | 分布式恢复流程 |
| 合规审计 | 无法审计签名历史 | HSM 有完整审计日志 |

## 模块与 Demo

### 1. HSM（硬件安全模块）

HSM 是专用硬件设备，私钥在芯片内部生成且**永不可导出**。签名操作在 HSM 内部完成，外部只能发送待签名数据并接收签名结果。

```
┌─────────────────────────────────────────────┐
│                  Application                 │
│  "Sign this message: 0xdeadbeef"            │
└────────────────┬────────────────────────────┘
                 │ PKCS#11 / API
                 ▼
┌─────────────────────────────────────────────┐
│                   HSM                        │
│  ┌───────────────────────────────────────┐   │
│  │  Secure Enclave (防篡改硬件)           │   │
│  │  ┌─────────┐                          │   │
│  │  │ 私钥 #1  │  ← 永不出 HSM           │   │
│  │  ├─────────┤                          │   │
│  │  │ 私钥 #2  │                          │   │
│  │  └─────────┘                          │   │
│  │  Sign(data) → signature               │   │
│  └───────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

```go
// Go: 使用 AWS CloudHSM 签名以太坊交易
package main

import (
    "crypto/ecdsa"
    "github.com/ethereum/go-ethereum/crypto"
    "github.com/aws/aws-sdk-go/service/cloudhsmv2"
)

// 注意：实际中 CloudHSM 通过 PKCS#11 接口交互
// 以下为概念性代码

func signWithHSM(txHash []byte) ([]byte, error) {
    // 1. 建立与 HSM 的 PKCS#11 会话
    session, err := pkcs11Login()
    if err != nil {
        return nil, err
    }
    defer session.Logout()

    // 2. 查找私钥对象（私钥存储在 HSM 中，通过 label 引用）
    privateKey, err := session.FindKey("ethereum-signer-1")
    if err != nil {
        return nil, err
    }

    // 3. 在 HSM 内部签名
    signature, err := session.Sign(privateKey, txHash)
    if err != nil {
        return nil, err
    }

    return signature, nil
}

// 使用 HSM 签名原始以太坊交易
func signEthereumTx(tx *types.Transaction, chainID *big.Int) ([]byte, error) {
    signer := types.NewEIP155Signer(chainID)
    txHash := signer.Hash(tx).Bytes()
    return signWithHSM(txHash)
}
```

```bash
# AWS CloudHSM 部署
# 1. 创建 HSM 集群
aws cloudhsmv2 create-cluster \
  --hsm-type hsm1.medium \
  --subnet-ids subnet-xxx subnet-yyy

# 2. 创建 HSM 实例
aws cloudhsmv2 create-hsm --cluster-id <cluster-id>

# 3. 初始化并激活
# (需要 signer certificates)
```

### 2. MPC-TSS（多方计算门限签名）

私钥被拆分为 N 个分片，至少需要 T 个分片协作才能生成签名。**私钥从未在任何单一位置完整出现**。

```rust
// 概念性代码：使用 MPC-TSS 签名
// 基于 GG20 协议（实际实现如 ZenGo multi-party-ecdsa）

// 分片持有者 A
struct SignerPartyA {
    key_share: KeyShare,
    party_index: u16,
}

// 分片持有者 B
struct SignerPartyB {
    key_share: KeyShare,
    party_index: u16,
}

// 多方签名流程
async fn threshold_sign(message: &[u8]) -> Result<Signature> {
    let party_a = SignerPartyA::new(key_share_a, 0);
    let party_b = SignerPartyB::new(key_share_b, 1);

    // Round 1: 各方生成随机 nonce 分片并交换承诺
    let (commit_a, state_a) = party_a.generate_commitment();
    let (commit_b, state_b) = party_b.generate_commitment();

    // Round 2: 交换 nonce 公开值
    let (reveal_a, state_a) = party_a.reveal_nonce(state_a, commit_b);
    let (reveal_b, state_b) = party_b.reveal_nonce(state_b, commit_a);

    // Round 3: 计算签名分片
    let sig_share_a = party_a.sign(state_a, message, reveal_b);
    let sig_share_b = party_b.sign(state_b, message, reveal_a);

    // 组合签名
    let signature = combine_signatures(&[sig_share_a, sig_share_b])?;

    Ok(signature)
}
```

```yaml
# MPC 企业部署架构
wallet_architecture:
  key_shards:
    - shard_id: 1
      location: "AWS KMS (us-east-1)"
      owner: "DevOps Team"
    - shard_id: 2
      location: "Azure Key Vault (eu-west)"
      owner: "Security Team"
    - shard_id: 3
      location: "On-prem HSM"
      owner: "CTO"
    - shard_id: 4
      location: "CEO's hardware wallet"
      owner: "CEO"
    - shard_id: 5
      location: "Physical safe (paper backup)"
      owner: "Board"

  threshold: 3  # 至少需要 3/5 分片才能签名
  
  policies:
    - "热钱包交易: 3/5 签名 (自动化)"
    - "大额转账 (>$1M): 4/5 签名 (需要 CEO 参与)"
    - "合约升级: 5/5 签名 (需要全票)"

  recovery:
    - "任意单个分片泄露: 轮换所有分片"
    - "2 个分片丢失: 仍可操作 (3/5 > 2 丢失)"
    - "3 个分片丢失: 启动灾难恢复流程"
```

### 3. SSS（Shamir 秘密共享）

将私钥拆分为 N 份，任意 T 份可以恢复原始私钥。不同于 MPC（私钥从未重组），SSS 允许在需要时重组私钥。

```python
# Python: Shamir 秘密共享
from secretsharing import SecretSharer

# 将私钥拆分为 5 份，任意 3 份可恢复
private_key = "0x1234567890abcdef..."  # 64 字符的 hex

# 拆分
shares = SecretSharer.split_secret(
    private_key,
    share_threshold=3,  # 需要 3 份恢复
    num_shares=5,        # 共 5 份
)

print("Share 1 (给 Alice):", shares[0])
print("Share 2 (给 Bob):", shares[1])
print("Share 3 (给 Charlie):", shares[2])
print("Share 4 (备份 1):", shares[3])
print("Share 5 (备份 2):", shares[4])

# 恢复（需要任意 3 份）
recovered_key = SecretSharer.recover_secret([
    shares[0], shares[2], shares[4],  # Alice + Charlie + 备份2
])
assert recovered_key == private_key
```

```solidity
// Solidity: 链上 SSS 验证
contract ShamirVerification {
    // 验证提交的分片是否属于某个秘密
    // 使用 Lagrange 插值

    function recoverFromShares(
        uint256[] memory xValues,  // 分片序号
        uint256[] memory yValues   // 分片值
    ) public pure returns (uint256) {
        require(xValues.length == yValues.length, "Mismatch");
        require(xValues.length >= 2, "Need at least 2 shares");

        uint256 result = 0;
        for (uint256 i = 0; i < xValues.length; i++) {
            uint256 term = yValues[i];
            for (uint256 j = 0; j < xValues.length; j++) {
                if (i != j) {
                    // term *= (0 - x_j) / (x_i - x_j)
                    term = term * (0 - xValues[j]) / (xValues[i] - xValues[j]);
                }
            }
            result += term;
        }
        return result; // 恢复的秘密（常数项）
    }
}
```

### 4. 分层密钥管理架构

```
┌─────────────────────────────────────────────────────────┐
│                    Root of Trust                          │
│              (硬件钱包 + 物理保险箱)                        │
│         用于：灾难恢复、合约升级                             │
├─────────────────────────────────────────────────────────┤
│                    Signing Keys                           │
│          (HSM / MPC-TSS 3-of-5)                          │
│         用于：日常协议操作签名                               │
├─────────────────────────────────────────────────────────┤
│                    Session Keys                           │
│          (KMS，自动轮换，短期有效)                          │
│         用于：高频 API 签名                                │
├─────────────────────────────────────────────────────────┤
│                    Ephemeral Keys                         │
│          (内存中生成，用完即弃)                              │
│         用于：单次交易、Gas 赞助                            │
└─────────────────────────────────────────────────────────┘
```

```typescript
// 密钥生命周期管理
interface KeyLifecycle {
  // 1. 生成
  generate(): {
    root: "HSM 内部生成，永不导出"
    signing: "MPC 分布式生成（DKG）"
    session: "KMS 自动创建，1 小时 TTL"
  }

  // 2. 存储
  storage: {
    root: "Hardware Wallet + Physical Safe + Bank Vault"
    signing: "5 个独立 HSM/Cloud KMS，分布在 3 个地理区域"
    session: "内存 + 加密的 KMS"
  }

  // 3. 使用
  usage: {
    root: "年度灾难恢复演练"
    signing: "每日协议操作 (< $100K 自动，> $100K 需人工)"
    session: "API 高频签名 (自动)"
  }

  // 4. 轮换
  rotation: {
    root: "Never rotates (but can migrate)"
    signing: "每 90 天或泄露时轮换"
    session: "每小时自动轮换"
  }

  // 5. 撤销
  revocation: {
    root: "销毁所有分片 → 资产永久锁定"
    signing: "标记已泄露 → 发起轮换 → 旧密钥废弃"
    session: "自动过期"
  }
}
```

### 5. 安全操作手册（Runbook）

```yaml
# 密钥泄露应急响应
incident_response:
  phase_1_detect:
    - "监控系统检测到异常交易"
    - "或团队成员报告密钥泄露"
    - "立即通知安全负责人和 CTO"

  phase_2_contain:
    - "暂停协议操作（如果可暂停）"
    - "将剩余资产转移到安全地址"
    - "标识泄露的密钥分片"
    - "通知交易所/桥暂停相关资产"

  phase_3_eradicate:
    - "发起 MPC 密钥轮换（使用未泄露分片）"
    - "生成新的分片集"
    - "废弃所有旧分片"
    - "更新所有智能合约的签名者集合"

  phase_4_recover:
    - "逐步恢复协议操作"
    - "部署新合约（如签名地址刻在合约中）"
    - "外部安全审计"

  phase_5_lessons:
    - "根因分析（RCA）"
    - "更新安全策略"
    - "全体员工安全意识培训"
    - "公开 Post-mortem"
```

## 核心原理

### 密钥管理的安全模型

区块链的密钥管理本质上是一个**秘密分散与恢复**的问题——如何确保私钥只有授权方可以使用，同时避免单点故障。

**三大方案对比**：

| 方案 | 原理 | 安全假设 | 适用场景 |
|------|------|----------|----------|
| HSM (硬件安全模块) | 私钥在防篡改硬件芯片中生成和签名，永远不离开芯片 | 物理安全 + 芯片不可克隆 | 交易所热钱包 |
| MPC (多方计算) | 私钥被分割为 N 个分片，M 个分片联合签名但不重组私钥 | 不超过 M-1 个节点被攻破 | 机构托管 |
| 多签 (Multi-sig) | M-of-N 个独立私钥分别签名，合约验证签名数量 | 不超过 N-M 个私钥被盗 | DAO 金库 |

```mermaid
graph TD
    subgraph "MPC 签名流程: 私钥永不重组"
        A[私钥分片 1<br/>服务器 A] -->|"分片签名 σ1"| COMBINE[MPC 协议<br/>组合签名]
        B[私钥分片 2<br/>服务器 B] -->|"分片签名 σ2"| COMBINE
        C[私钥分片 3<br/>服务器 C] -->|"分片签名 σ3"| COMBINE
        COMBINE --> SIG[完整签名 σ]
    end

    subgraph "对比: 单私钥方案"
        D[完整私钥] --> SIGN[签名]
        SIGN --> SIG2[完整签名 σ]
    end

    style A fill:#60a5fa,color:#000
    style B fill:#60a5fa,color:#000
    style C fill:#60a5fa,color:#000
    style D fill:#f87171,color:#000
```

### Shamir 秘密共享的数学原理

MPC 的数学基础是 **Shamir's Secret Sharing (SSS)**：

给定秘密值 S（私钥），在有限域 F_p 上构造一个 t-1 次多项式：
```
f(x) = S + a₁x + a₂x² + ... + a_{t-1}x^{t-1}  (mod p)
```

分发给 N 个参与者向量对 (i, f(i))。任意 t 个分片可以通过拉格朗日插值恢复 f(0) = S，而 t-1 个分片无法获得任何关于 S 的信息。

**关键安全属性**：
- **隐私性**：≤ t-1 个分片不泄露私钥任何位的信息
- **可恢复性**：≥ t 个分片可以重建签名（TSS 协议中甚至不需要重建私钥本身）
- **Proactive Refresh**：定期刷新分片而不改变私钥，对抗长期攻击者

## 面试核心

### Q1: HSM 和 MPC 如何选择？
| 维度 | HSM | MPC |
|------|-----|-----|
| 安全性 | 物理硬件，防篡改 | 数学安全，无单点 |
| 单点故障 | 硬件损坏 → 私钥丢失 | 允许 <= (N-T) 节点丢失 |
| 签名速度 | 快（单设备） | 较慢（网络通信） |
| 运营成本 | 硬件采购 + 运维 | 云服务 + 网络 |
| 地理分布 | 通常单机房 | 天然分布 |
| 合规 | FIPS 140-2 Level 3 | 正在标准化 |

**推荐**：高安全性场景用 MPC（防内鬼 + 容灾），监管合规需要 HSM 硬件认证。最佳实践是 **HSM 保护的 MPC 节点**：每个 MPC 节点运行在独立 HSM 中。

### Q2: Shamir 秘密共享和 MPC 的核心区别？
- **SSS**：私钥在恢复时会**完整出现在内存中**。适合冷存储备份（私钥重组只在极端情况下发生）。
- **MPC-TSS**：私钥**从未完整出现**。各持有方协作计算签名分片，组合成完整签名，但私钥本身从未被重构。适合日常签名操作。

RPKI：[5 个独立 HSM/Cloud KMS 分片，至少 3 个协作才能签名的日常操作]

### Q3: 什么是 DKG（分布式密钥生成）？
DKG 是 MPC 系统初始化时的协议：N 方一起生成一个公钥和对每个方的私钥分片，**但没有人知道完整的私钥**。任何人永远无法单方面控制钱包。

### Q4: 如何处理「CEO 离职后还持有分片」的问题？
- **Proactive Refresh**：不改变公钥，定期刷新分片（旧分片作废）
- **强制轮换**：所有分片持有者重新执行 DKG，生成新公钥，迁移资产
- **M-of-N 设计**：确保即使 CEO 不合作，仍有足够分片（M >= 需要操作的分片数）
- **法律约束**：雇佣合同 + NDA + 离职流程中强制销毁分片

## 参考资料

- [EIP-2333: BLS12-381 密钥派生](https://eips.ethereum.org/EIPS/eip-2333) — 以太坊 2.0 密钥派生标准
- [MPC 钱包技术白皮书](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-4337.md) — EIP-4337 中的账户抽象与密钥管理
- [Gnosis Safe 文档](https://docs.safe.global/) — 多签钱包和安全账户管理
- [Ledger 硬件钱包](https://www.ledger.com/) — 主流硬件钱包方案
- [AWS KMS 文档](https://docs.aws.amazon.com/kms/) — AWS 密钥管理服务
- [Hashicorp Vault](https://www.vaultproject.io/) — 密钥管理和加密即服务平台
