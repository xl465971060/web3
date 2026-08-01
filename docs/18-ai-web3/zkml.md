# zkML 与链上 AI（EZKL / OpML / Ritual / 去中心化推理）

## 背景与痛点

链上 AI 试图将机器学习模型的推理过程搬到区块链上——让智能合约能够"看到"链下数据并基于 AI 模型做出决策，而不需要信任任何链下 oracle。这结合了零知识证明（ZK）和机器学习（ML）。

核心痛点：**(1) 计算量爆炸**——ML 模型推理（尤其深度神经网络）的计算量远超 EVM 的处理能力，直接在链上跑 GPT 是不可能的；**(2) 验证 vs 执行**——我们不需要在链上跑模型（执行），只需要在链上验证"某人在链下正确跑了模型"（验证）。zkML 用 ZKP 解决：Prover 链下推理 + 生成证明，链上只验证证明；**(3) 模型隐私**——某些场景中模型本身就是商业机密（如量化交易模型），如何在证明正确推理的同时不暴露模型参数？**(4) 去中心化推理网络**——如何搭建一个去中心化的 AI 推理市场，让用户付费使用、节点提供计算并证明正确？

## 核心模块

### 1. zkML —— ZK 证明 ML 推理

```python
# EZKL: 将 ONNX 模型编译为 ZK 电路
import ezkl

# 1. 导出已训练好的模型为 ONNX
model = load_trained_model()
torch.onnx.export(model, dummy_input, "model.onnx")

# 2. 用 EZKL 编译模型
ezkl.gen_settings("model.onnx", "settings.json")
ezkl.calibrate_settings("model.onnx", "data.json", "settings.json")
ezkl.compile_circuit("model.onnx", "model.ezkl", "settings.json")

# 3. 生成证明（链下）
ezkl.gen_witness("data.json", "model.ezkl", "witness.json")
ezkl.prove("witness.json", "model.ezkl", "pk.key", "proof.json")

# 4. 链上验证
ezkl.create_evm_verifier(
    "model.ezkl", "vk.key", "settings.json",
    sol_code_path="Verifier.sol", abi_path="Verifier.abi"
)
# 部署 Verifier.sol 到链上
# 任何输入 + proof -> verifier.verify() -> true/false
```

```solidity
// 链上 ZK 验证合约（由 EZKL 自动生成）
contract Verifier {
    function verify(
        uint256[] calldata proof,
        uint256[] calldata inputs
    ) external view returns (bool) {
        // EZKL 生成的 Groth16 验证逻辑
        // Gas cost: ~230k for typical model
    }
}

// 使用示例：链上信用评分
contract CreditScorer {
    Verifier public verifier;

    function checkCreditScore(
        address user,
        uint256[] calldata zkProof,
        uint256[] calldata scores
    ) external returns (uint256) {
        require(verifier.verify(zkProof, scores), "invalid proof");
        if (scores[0] > 700) {
            // 批准贷款
        }
    }
}
```

### 2. OpML —— Optimistic ML

```solidity
// OpML: 乐观验证（类似 Optimistic Rollup）
// 默认信任推理结果，挑战期可以质疑

contract OptimisticML {
    struct InferenceResult {
        bytes32 modelHash;
        bytes32 inputHash;
        bytes output;
        uint256 timestamp;
        bool challenged;
        bool finalized;
    }

    mapping(bytes32 => InferenceResult) public results;

    function submitInference(
        bytes32 modelHash,
        bytes32 inputHash,
        bytes calldata output
    ) external {
        bytes32 resultId = keccak256(abi.encodePacked(modelHash, inputHash));
        results[resultId] = InferenceResult(
            modelHash, inputHash, output, block.timestamp, false, false
        );
    }

    function challenge(bytes32 resultId) external payable {
        require(msg.value >= CHALLENGE_BOND);
        // 链上重新运行模型或交互式验证
    }
}
```

### 3. Ritual —— 去中心化 AI 推理网络

```solidity
contract RitualInfernet {
    struct InferenceRequest {
        address requester;
        bytes32 modelId;
        bytes input;
        address callbackContract;
        bytes4 callbackSelector;
    }

    function requestInference(
        bytes32 modelId,
        bytes calldata input,
        address callbackContract
    ) external payable returns (uint256 requestId) {
        // 1. 用户支付费用
        // 2. 事件被 AVS 节点监听
        // 3. 节点运行模型推理
        // 4. 节点调用 callback 返回结果
        // 5. 如果节点作恶或离线 -> slashing
    }
}
```

### 4. 去中心化推理市场对比

| 项目 | 验证方式 | 模型支持 | 延迟 | 适用场景 |
|------|---------|---------|------|---------|
| EZKL | zkSNARK | 中小型 ONNX | 高 | 高价值决策 |
| OpML | Optimistic | 任意模型 | 低 | 高频推理 |
| Ritual | AVS 经济安全 | 任意模型 | 中 | 通用推理 |
| Giza | zkML + StarkNet | 中小型模型 | 中 | DeFi 策略 |

## 核心原理

### zkML 的核心电路

zkML（Zero-Knowledge Machine Learning）的核心是**将 ML 推理过程编码为 ZK 电路**：

```mermaid
graph LR
    INPUT["输入 x<br/>(图像/交易/数据)"] --> MODEL["ML 模型<br/>(CNN/Transformer)"]
    MODEL --> OUTPUT["输出 y<br/>(分类/预测)"]
    
    MODEL --> CIRCUIT["ZK 电路<br/>(算术化 ML 运算)"]
    INPUT --> CIRCUIT
    
    CIRCUIT --> PROOF["π = Prove(w, x, y)<br/>ZK 证明"]

    subgraph "链上验证"
        VERIFY["Verifier 合约<br/>verify(π, x, y)"]
    end

    PROOF --> VERIFY
    VERIFY --> RESULT{验证结果}
    RESULT -->|✅| ACCEPT["接受推理结果"]
    RESULT -->|❌| REJECT["拒绝"]

    style CIRCUIT fill:#60a5fa,color:#000
    style PROOF fill:#fbbf24,color:#000
    style VERIFY fill:#4ade80,color:#000
```

### 为什么 zkML 很难？

ML 推理的核心运算（矩阵乘法、ReLU、Softmax）在 ZK 电路中极其昂贵：

- 一个简单的 MNIST CNN 推理需要 ~10^6 个乘法门
- GPT-2 级别的 Transformer 推理需要 ~10^12 个门
- 当前 zkML 仅适用于小型模型（决策树、轻量 CNN）

**简化方案**：OpML（Optimistic ML）——用 Optimistic Rollup 的思路，乐观假设推理正确 + 挑战期，避免完整 ZK 证明。

## 面试痛点与核心逻辑

**Q: zkML 和 OpML 的区别？**
- zkML: 密码学保证（数学证明），信任最小化，但证明生成成本高
- OpML: 经济保证（挑战期 + 质押），成本低，但有挑战期延迟
- 类比：ZK-Rollup vs Optimistic Rollup

**Q: 为什么不能直接在 EVM 中跑 ML 模型？**
- EVM 每步执行需要 gas，ML 推理有数百万步运算
- 即使在 L2 上，大模型推理也不可行
- 解决方案：链下计算 + 链上验证（ZKP 或 Optimistic）

**Q: zkML 的实际应用场景？**
- 链上信用评分（Aave 的信用委托）
- 去中心化 KYC（zkKYC）
- AI 驱动的 DeFi 策略（Giza）
- 联邦学习（隐私保护 AI 训练）

**核心逻辑**：链上 AI = 链下计算 + 链上验证（zkML/OpML）——让智能合约获得 AI 的超能力而不需要超额的 gas。

## 参考资料

- [EZKL 文档](https://docs.ezkl.xyz/) — 零知识机器学习证明框架
- [Modulus Labs 文档](https://docs.modulus.xyz/) — ZKML 基础设施和验证
- [Giza: ZKML 平台](https://docs.gizatech.xyz/) — 零知识机器学习部署平台
- [ZKML 研究论文](https://arxiv.org/abs/2306.01115) — "ZKML: 零知识机器学习"学术论文
- [RISC Zero ZKVM](https://dev.risczero.com/api/) — 通用零知识虚拟机
- [Worldcoin (World) ZKML](https://worldcoin.org/blog/worldcoin/proving-humanity-with-zkml) — Worldcoin 使用 ZKML 验证人类身份
