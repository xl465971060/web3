# AI Agent + 区块链（LangChain / GOAT SDK / Eliza / 自主交易）

## 背景与痛点

AI Agent 的下一波爆发点在于"能自主花钱"——当前 LLM 可以生成文本、写代码、分析数据，但无法自主执行需要资金的操作。给 Agent 一个加密钱包，让它自主支付 API 费用、参与 DeFi、委托计算资源，这将打开全新的自主经济范式。

核心痛点：**(1) Agent 的安全边界**——Agent 拥有私钥意味着它可以实时花钱。如何限制它的权限（日限额、白名单地址、仅限特定协议）？**(2) 链上上下文理解**——LLM 如何理解"用 1 ETH swap 成 USDC"并构造正确的合约调用？**(3) 工具集成**——Agent 需要同时理解链上世界（读取合约状态、构造交易）和链下世界（搜索 Twitter、发送邮件）；**(4) 自主交易的风险**——Agent 可能在缺乏上下文的情况下做出亏损决策（比如在流动性极差的池子 swap）。

## 核心模块

### 1. GOAT SDK —— 给 Agent 装上钱包

```typescript
// GOAT (Great Onchain Agent Toolkit) SDK
import { getOnChainTools } from '@goat-sdk/adapter-vercel-ai'
import { viem } from '@goat-sdk/wallet-viem'
import { erc20 } from '@goat-sdk/plugin-erc20'
import { uniswap } from '@goat-sdk/plugin-uniswap'
import { createWalletClient, http } from 'viem'
import { privateKeyToAccount } from 'viem/accounts'
import { mainnet } from 'viem/chains'

const account = privateKeyToAccount(
  process.env.AGENT_PRIVATE_KEY as `0x${string}`
)
const walletClient = createWalletClient({
  account,
  chain: mainnet,
  transport: http(process.env.RPC_URL),
})

const tools = await getOnChainTools({
  wallet: viem(walletClient),
  plugins: [
    erc20({ tokens: ['USDC', 'WETH', 'DAI'] }),
    uniswap({ baseTokens: ['WETH', 'USDC'] }),
  ],
})
```

```typescript
// Agent 使用 Vercel AI SDK 做推理 + 链上执行
import { generateText } from 'ai'
import { openai } from '@ai-sdk/openai'

async function runAgent(userPrompt: string) {
  const result = await generateText({
    model: openai('gpt-4o'),
    tools,
    maxSteps: 10,
    prompt: `You are a DeFi agent with a wallet.
Current balance: ${await getBalance()}

User request: ${userPrompt}

Before executing any transaction:
1. Check token balances and allowances
2. Validate the swap route has sufficient liquidity
3. Never use more than 10% of balance per trade
4. Report the expected outcome before signing`,
  })

  console.log('Agent actions:', result.toolCalls)
  console.log('Response:', result.text)
}

await runAgent('Swap 0.5 ETH for USDC at the best rate')
```

### 2. Eliza —— 自主社交 Agent

```typescript
// ElizaOS: 为 Agent 提供多平台接入能力
// eliza.config.ts
export default {
  agent: {
    name: 'DeFiHelper',
    bio: 'I help users interact with DeFi protocols',
    model: 'gpt-4o',
    plugins: [
      '@elizaos/plugin-twitter',
      '@elizaos/plugin-discord',
      '@elizaos/plugin-evm',
      '@elizaos/plugin-goat',
    ],
    character: {
      systemPrompt: `You manage a DeFi portfolio.
- Max trade size: 1 ETH
- Only interact with verified contracts
- Always explain what you're doing`,
    },
  },
}
```

### 3. LangChain + 合约调用

```python
from langchain.agents import initialize_agent, Tool
from langchain.llms import OpenAI
from web3 import Web3

w3 = Web3(Web3.HTTPProvider('https://mainnet.infura.io/v3/YOUR_KEY'))

def get_token_balance(token_address: str, wallet_address: str) -> str:
    """Get ERC-20 token balance for a wallet"""
    contract = w3.eth.contract(address=token_address, abi=ERC20_ABI)
    balance = contract.functions.balanceOf(wallet_address).call()
    return w3.from_wei(balance, 'ether')

def swap_tokens(token_in: str, token_out: str, amount_in: float) -> str:
    """Swap tokens using Uniswap V3 router"""
    router = w3.eth.contract(address=UNISWAP_ROUTER, abi=ROUTER_ABI)
    token_contract = w3.eth.contract(address=token_in, abi=ERC20_ABI)
    approve_tx = token_contract.functions.approve(
        UNISWAP_ROUTER, w3.to_wei(amount_in, 'ether')
    ).build_transaction({'from': AGENT_ADDRESS})
    swap_tx = router.functions.exactInputSingle({
        'tokenIn': token_in,
        'tokenOut': token_out,
        'fee': 3000,
        'recipient': AGENT_ADDRESS,
        'deadline': int(time.time()) + 1800,
        'amountIn': w3.to_wei(amount_in, 'ether'),
        'amountOutMinimum': 0,
        'sqrtPriceLimitX96': 0,
    }).build_transaction({'from': AGENT_ADDRESS})
    return f"Swap tx prepared: {swap_tx}"

tools = [
    Tool(name="GetTokenBalance", func=get_token_balance, description="Get ERC20 balance"),
    Tool(name="SwapTokens", func=swap_tokens, description="Swap tokens via Uniswap"),
]

agent = initialize_agent(tools, llm, agent="zero-shot-react-description", verbose=True)
agent.run("Check my USDC balance and swap 100 USDC to ETH if gas is low")
```

### 4. Agent 安全护栏

```solidity
contract AgentVault {
    address public agent;
    uint256 public dailyLimit;
    uint256 public spentToday;
    uint256 public lastResetDay;
    mapping(address => bool) public whitelistedTokens;

    modifier onlyAgent() {
        require(msg.sender == agent, "only agent");
        _;
    }

    modifier withinLimit(uint256 amount) {
        if (block.timestamp / 1 days > lastResetDay / 1 days) {
            spentToday = 0;
            lastResetDay = block.timestamp;
        }
        require(spentToday + amount <= dailyLimit, "daily limit exceeded");
        _;
        spentToday += amount;
    }

    function swap(
        address token,
        uint256 amount,
        bytes calldata swapData
    ) external onlyAgent withinLimit(amount) {
        require(whitelistedTokens[token], "token not whitelisted");
        // execute swap...
    }
}
```

## 核心原理

### AI Agent 的认知-行动循环

AI Agent 与普通 LLM Chatbot 的本质区别在于**自主性**：Agent 能在不依赖人类每步指令的情况下完成多步骤复杂目标。

```mermaid
graph TD
    GOAL[🎯 用户目标<br/>"帮我用 100 USDC 在 Uniswap 上买 ETH"] --> OBSERVE[👁️ 观察<br/>查询余额/价格/Gas]
    OBSERVE --> THINK[🧠 推理<br/>分析最优路径]
    THINK --> ACT[🤖 行动<br/>调用合约/签名交易]
    ACT --> OBSERVE

    subgraph "工具层 (Tools)"
        T1["💰 钱包工具<br/>(sign/sendTx/getBalance)"]
        T2["📊 市场数据<br/>(getPrice/getPoolInfo)"]
        T3["🔗 合约交互<br/>(approve/swap/addLiquidity)"]
    end

    ACT --> T1
    ACT --> T2
    ACT --> T3

    style GOAL fill:#4ade80,color:#000
    style THINK fill:#60a5fa,color:#000
    style ACT fill:#fbbf24,color:#000
```

### Web3 Agent 的特殊挑战

传统 Agent 调用 REST API，而 Web3 Agent 需要：
- **交易签名**：需要私钥/钱包集成（GOAT SDK 提供 `walletClient`）
- **Gas 管理**：每笔链上操作需要估算和支付 Gas
- **确定性**：发送的交易需要等待区块确认，不能撤销
- **安全性**：Agent 错误可能导致资金永久损失（不可逆）

## 面试痛点与核心逻辑

**Q: AI Agent 与传统 Bot 的区别？**
- 当前 AI 只能"提议"，无法"执行"
- 有钱包的 Agent 可以自动支付 API 费用、参与 DeFi 策略、委托计算资源
- Agent-to-Agent 经济是下一个重要范式

**Q: Agent 自主交易的最大风险是什么？**
- 幻觉：LLM 可能生成错误的合约地址或参数
- 无限循环：Agent 可能不断 swap 消耗 gas
- 缓解：多层护栏——合约层（dailyLimit + whitelist）+ 提示词约束 + 人类审批阈值

**Q: GOAT SDK 和 LangChain 怎么选？**
- GOAT SDK: Web3 原生，类型安全，开箱即用（viem + wagmi + plugins）
- LangChain: 通用 AI 框架，Web3 是其中一个 Tool，需要自己封装
- 推荐：Web3 Agent 用 GOAT SDK，通用 Agent 用 LangChain

**核心逻辑**：AI Agent + 钱包 = 从"建议型 AI"进化为"执行型 AI"——这是 Web3 原生 AI 经济的临界点。

## 参考资料

- [ElizaOS 文档](https://elizaos.github.io/eliza/) — Web3 AI Agent 框架
- [LangChain 文档](https://python.langchain.com/docs/) — LLM 应用开发框架
- [AutoGPT 文档](https://docs.agpt.co/) — 自主 AI Agent 框架
- [Fetch.ai 文档](https://docs.fetch.ai/) — 去中心化 AI Agent 经济
- [Truth Terminal 博客](https://truthterminal.blog/) — AI Agent 叙事和 Web3 文化
- [Virtuals Protocol](https://docs.virtuals.io/) — AI Agent 创建和代币化平台
