# LayerZero（端点 / 预言机 + 中继器 / OFT 标准）

## 背景与痛点

LayerZero 是一个全链互操作性协议，采用"超轻节点"架构实现跨链消息传递。与传统的桥不同，LayerZero 不管理资产——它只负责传递消息。资产桥（如 Stargate）构建在 LayerZero 之上。

核心痛点：**(1) 为什么不用原生桥？**——每条 L2 都有自己的原生桥，但跨链组合数 O(n²)，每条 x 每条都需要一个桥。LayerZero 提供统一接口连接所有链；**(2) 信任模型**——LayerZero 使用 Oracle + Relayer 双重验证模型。只要 Oracle 和 Relayer 不同时作恶，消息就是安全的；**(3) OFT（Omnichain Fungible Token）**——一种可以在所有支持链上自由转移的代币标准，不需要 wrapped token。

## 核心模块

### 1. 架构：Endpoint + Oracle + Relayer

```
源链                          目标链
┌─────────┐                ┌─────────┐
│ User App│                │ User App│
└────┬────┘                └────┬────┘
     │                          │
┌────▼────┐                ┌────▼────┐
│Endpoint │                │Endpoint │
└────┬────┘                └────┬────┘
     │                          ▲
     ├──→ Oracle ──→ block header ──┤
     │                          ▲
     └──→ Relayer ──→ tx proof ─────┘

安全性: Oracle + Relayer 必须同时作恶才能伪造消息
(类似 2/2 多签，但 Oracle 和 Relayer 是独立实体)
```

### 2. 发送跨链消息

```solidity
// 源链合约
contract MyOApp is OApp {
    constructor(address _endpoint) OApp(_endpoint, msg.sender) {}
    
    function sendMessage(uint32 dstEid, string memory message) external payable {
        bytes memory payload = abi.encode(message);
        
        // 构造 LayerZero 消息
        _lzSend(
            dstEid,                    // 目标链 ID
            payload,                   // 任意数据
            MessagingOptions(          // 消息选项
                msg.value,            // 预付 gas
                200000                // gas limit on destination
            ),
            msg.sender                 // 退款地址
        );
    }
}

// 目标链合约
contract MyOAppReceiver is OAppReceiver {
    function _lzReceive(
        Origin calldata _origin,       // {srcEid, sender, nonce}
        bytes32 _guid,                 // 全局唯一 ID
        bytes calldata payload,        // 消息内容
        address _executor,
        bytes calldata _extraData
    ) internal override {
        string memory message = abi.decode(payload, (string));
        // 处理消息...
        emit MessageReceived(_origin.srcEid, message);
    }
}
```

### 3. OFT（Omnichain Fungible Token）

```solidity
// OFT —— 可在所有链上自由转移的 token
contract MyOFT is OFT {
    constructor(
        address _lzEndpoint,
        address _delegate
    ) OFT("My Omnichain Token", "MOFT", _lzEndpoint, _delegate) {
        // 在部署时 mint 总供应量到 deployer
        _mint(msg.sender, 1_000_000 * 10 ** decimals());
    }
}

// 用户使用 OFT:
// 在 ETH 链上: oft.sendFrom(ETH, arbEid, user, amount)
// 在 ARB 链上: 接收者自动收到 MOFT
// Total supply 始终一致（Burn on source, Mint on dest）
```

```typescript
// 前端调用 OFT 跨链转账
import { createOFTAdapter } from '@layerzerolabs/oft-adapter'

const oft = createOFTAdapter({
  tokenAddress: '0xMOFTAddress',
  endpointAddress: '0xEndpoint',
  signer,
})

// 从 Ethereum 发送 100 MOFT 到 Arbitrum
await oft.send({
  dstChainId: 110,  // Arbitrum LayerZero chain ID
  to: '0xRecipient',
  amount: parseEther('100'),
})
```

### 4. 安全配置

```solidity
// 设置跨链消息的安全参数
contract SecureOApp is OApp {
    // 设置每个目标链的执行选项
    function setEnforcedOptions(
        EnforcedOptionParam[] calldata _enforcedOptions
    ) external onlyOwner {
        // options[destEid] = {
        //   gasLimit: 200000,
        //   value: msg.value (原生 gas)
        // }
    }
    
    // 设置同链的 peer（OApp 在目标链的地址）
    function setPeer(uint32 _eid, bytes32 _peer) external onlyOwner {
        peers[_eid] = _peer;
    }
}
```

## 核心原理

### LayerZero 的跨链消息传递

LayerZero 的核心设计是 **Ultra Light Node (ULN)**：不要求目标链运行源链的完整轻客户端，而是依赖两个独立的实体验证跨链消息。

```mermaid
sequenceDiagram
    participant UA as 用户应用 (OApp)
    participant EP_A as Endpoint (链 A)
    participant Oracle as Oracle (Chainlink)
    participant Relayer as Relayer
    participant EP_B as Endpoint (链 B)
    participant UB as 用户应用 (链 B)

    UA->>EP_A: send(msg, destChainB)
    EP_A->>EP_A: 生成 packet (nonce, payload)
    EP_A->>Oracle: 请求 block header
    Oracle->>EP_B: 转发 block header

    EP_A->>Relayer: 请求 transaction proof
    Relayer->>EP_B: 转发 proof

    EP_B->>EP_B: 验证 proof 匹配 block header
    Note over EP_B: Oracle 和 Relayer 必须同时作恶<br/>才能伪造消息 (极少概率)

    EP_B->>UB: lzReceive(msg)
    UB-->>UB: ✅ 消息已接收
```

### 安全模型

LayerZero 的安全假设：**Oracle 和 Relayer 彼此独立，不同时作恶**。

- Oracle（默认 Chainlink）= 提供区块头
- Relayer（可由用户/应用自选）= 提供交易证明
- 两者勾结的概率 = 极低（Chainlink 有数十亿美元的经济安全）

这个设计使得 LayerZero 比"验证者多签"类型桥（如 Wormhole）更去信任化，但不如 IBC 的原生轻客户端验证。

## 面试痛点与核心逻辑

**Q: LayerZero 和原生桥的区别？**
- 原生桥：每条 L2 专属，lock & mint 模式，资产桥
- LayerZero：通用消息传递协议，不管理资产，资产功能由上层协议（OFT/Stargate）实现
- LayerZero 提供统一接口连接所有链，减少集成复杂度

**Q: Oracle + Relayer 为什么比单验证者更安全？**
- 单验证者 = 单点故障
- Oracle + Relayer: 需要两者同时作恶。Oracle 是 Chainlink 等去中心化预言机，Relayer 由 LayerZero 运营
- 两者独立，降低了 collusion 概率
- 用户可以自定义 Oracle 和 Relayer（选择自己信任的）

**Q: OFT vs Wrapped Token？**
- Wrapped Token: 每条链单独的 wrapped 版本（WETH on Arbitrum ≠ WETH on Optimism）
- OFT: 一个统一的 token 在所有链上使用（burn on source → mint on dest）
- OFT 无流动性碎片化问题，但需要 LayerZero 协议支持

**核心逻辑**：LayerZero = 跨链通信的 TCP/IP 层——不处理资产，只传递消息；上层可以构建任何应用（OFT/Stargate/跨链治理）。

## 参考资料

- [LayerZero 官方文档](https://docs.layerzero.network/) — 全链互操作性协议技术文档
- [LayerZero V2 白皮书](https://layerzero.network/publications/LayerZero_Whitepaper_V2.pdf) — LayerZero V2 协议设计
- [Stargate Finance](https://stargate.finance/) — LayerZero 原生跨链流动性协议
- [Omnichain Fungible Token (OFT)](https://docs.layerzero.network/v2/developers/evm/oft/quickstart) — LayerZero 全链代币标准
- [LZ Scan: 跨链浏览器](https://layerzeroscan.com/) — LayerZero 跨链交易分析工具
- [EIP-5164: Cross-Chain Execution](https://eips.ethereum.org/EIPS/eip-5164) — 跨链执行标准接口
