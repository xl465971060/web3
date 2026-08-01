# 多 Agent 系统（CrewAI / AutoGen / Swarm / Agent 经济）

## 背景与痛点

当单个 AI Agent 的能力不足以处理复杂任务时，多 Agent 系统（Multi-Agent System）通过角色分工和协作来解决问题。在 Web3 场景中，这体现为：一个 Agent 负责链上监控，一个负责策略分析，一个负责交易执行——三者协作形成一个自主的交易团队。

核心痛点：**(1) Agent 间通信协议**——Agent A 如何让 Agent B 执行一个任务并支付报酬？需要一个标准化的通信和支付协议；**(2) 信任与验证**——Agent A 声称自己完成了任务，Agent B 如何验证？在 Web3 中可以用 ZK 证明或经济质押来解决；**(3) 任务分配与调度**——多个 Agent 同时在线，如何避免重复工作？谁负责分配任务？**(4) Agent 经济模型**——如果 Agent 需要赚钱来支付 API/gas 费用，它的商业模式是什么？

## 核心模块

### 1. CrewAI —— 角色分工的 Agent 团队

```python
# CrewAI: 定义 Agent 角色和任务
from crewai import Agent, Task, Crew, Process

# 定义 Agent 角色
researcher = Agent(
    role='DeFi Researcher',
    goal='Discover profitable yield opportunities',
    backstory='You analyze on-chain data to find the best yield strategies',
    tools=[get_tvl_tool, get_apy_tool, get_risk_tool],
    verbose=True,
)

trader = Agent(
    role='DeFi Trader',
    goal='Execute trades with minimal slippage',
    backstory='You execute complex DeFi transactions across DEXes',
    tools=[swap_tool, bridge_tool, check_slippage_tool],
    verbose=True,
)

risk_manager = Agent(
    role='Risk Manager',
    goal='Ensure portfolio stays within risk parameters',
    backstory='You monitor exposure and prevent liquidation',
    tools=[check_collateral_tool, check_liquidation_tool],
    verbose=True,
)

# 定义任务
research_task = Task(
    description='Find top 3 yield opportunities with >10% APY and <5% risk score',
    agent=researcher,
    expected_output='A list of 3 opportunities with protocol, APY, TVL, and risk score',
)

execute_task = Task(
    description='Allocate 30% of idle USDC to the best opportunity found',
    agent=trader,
    context=[research_task],
    expected_output='Transaction hashes of executed trades',
)

monitor_task = Task(
    description='Monitor portfolio health every hour, alert if health factor < 1.5',
    agent=risk_manager,
    expected_output='Portfolio health report',
)

# 组建 Crew
yield_crew = Crew(
    agents=[researcher, trader, risk_manager],
    tasks=[research_task, execute_task, monitor_task],
    process=Process.sequential,  # 顺序执行
    verbose=True,
)

result = yield_crew.kickoff()
```

### 2. AutoGen —— 对话式多 Agent

```python
# AutoGen: Agent 通过对话协作
from autogen import AssistantAgent, UserProxyAgent, GroupChat, GroupChatManager

config = {"config_list": [{"model": "gpt-4", "api_key": "..."}]}

# 专门的 Agent
code_reviewer = AssistantAgent(
    name="SolidityAuditor",
    system_message="""You are a Solidity security auditor.
    Check for: reentrancy, overflow, access control, oracle manipulation.
    Always provide a severity rating (Critical/High/Medium/Low).""",
    llm_config=config,
)

developer = AssistantAgent(
    name="SolidityDev",
    system_message="You write secure Solidity code following best practices.",
    llm_config=config,
)

user = UserProxyAgent(
    name="User",
    human_input_mode="NEVER",
    code_execution_config={"work_dir": "coding"},
)

# 群聊协作
groupchat = GroupChat(
    agents=[user, developer, code_reviewer],
    messages=[],
    max_round=10,
)

manager = GroupChatManager(groupchat=groupchat, llm_config=config)

user.initiate_chat(
    manager,
    message="Write a staking contract with rewards, then audit it for security issues.",
)
```

### 3. OpenAI Swarm —— 轻量级 Agent 切换

```python
# Swarm: Agent 可以 handoff 给其他 Agent
from swarm import Swarm, Agent

client = Swarm()

def transfer_to_trader():
    """Handoff to trading agent for execution"""
    return trader_agent

def transfer_to_researcher():
    """Handoff to research agent for analysis"""
    return researcher_agent

coordinator = Agent(
    name="Coordinator",
    instructions="""Route user requests:
    - Research/analysis -> transfer to researcher
    - Trading/execution -> transfer to trader""",
    functions=[transfer_to_trader, transfer_to_researcher],
)

trader_agent = Agent(
    name="Trader",
    instructions="Execute trades. Confirm before signing.",
    functions=[check_balance, execute_swap, transfer_to_coordinator],
)

researcher_agent = Agent(
    name="Researcher",
    instructions="Analyze protocols. Return structured data.",
    functions=[analyze_protocol, fetch_apy, transfer_to_coordinator],
)

response = client.run(
    agent=coordinator,
    messages=[{"role": "user", "content": "Analyze Aave V3 yields and deposit 1000 USDC into the best pool"}],
)
```

### 4. Agent-to-Agent 支付

```solidity
// Agent 经济：Agent A 付费让 Agent B 执行任务
contract AgentMarketplace {
    struct Task {
        address requester;      // 发起任务的 Agent
        address assignee;       // 接受任务的 Agent
        string description;     // 任务描述（IPFS hash）
        uint256 reward;         // 报酬
        TaskStatus status;
    }

    enum TaskStatus { Open, Assigned, Completed, Disputed }

    mapping(uint256 => Task) public tasks;
    uint256 public taskCount;

    function createTask(string calldata description) external payable returns (uint256) {
        require(msg.value > 0, "must include reward");
        taskCount++;
        tasks[taskCount] = Task(msg.sender, address(0), description, msg.value, TaskStatus.Open);
        return taskCount;
    }

    function acceptTask(uint256 taskId) external {
        Task storage task = tasks[taskId];
        require(task.status == TaskStatus.Open, "not open");
        task.assignee = msg.sender;
        task.status = TaskStatus.Assigned;
    }

    function completeTask(uint256 taskId) external {
        Task storage task = tasks[taskId];
        require(msg.sender == task.assignee, "not assigned");
        task.status = TaskStatus.Completed;
        payable(task.assignee).transfer(task.reward);
    }

    function disputeTask(uint256 taskId) external {
        Task storage task = tasks[taskId];
        require(msg.sender == task.requester, "not requester");
        task.status = TaskStatus.Disputed;
        // 进入仲裁流程...
    }
}
```

## 核心原理

### 多 Agent 协作的拓扑

多 Agent 系统的核心不是"多个 LLM 一起聊天"，而是**分工 + 消息传递 + 共识机制**：

```mermaid
graph TD
    ORCH["🎯 Orchestrator<br/>(任务分解 + 调度)"] --> TRADER["📈 Trading Agent<br/>(市场分析 + 执行)"]
    ORCH --> SEC["🛡️ Security Agent<br/>(交易前安全检查)"]
    ORCH --> DATA["📊 Data Agent<br/>(链上数据聚合)"]

    TRADER -->|"发现套利机会"| ORCH
    SEC -->|"风险评分"| ORCH
    DATA -->|"价格/流动性数据"| ORCH

    ORCH --> EXEC["✅ 执行决策<br/>(多签/时间锁)"]

    style ORCH fill:#fbbf24,color:#000
    style TRADER fill:#60a5fa,color:#000
    style SEC fill:#f87171,color:#000
    style EXEC fill:#4ade80,color:#000
```

### 多 Agent 的共识问题

当多个 Agent 对同一决策产生分歧时，如何裁决？

- **投票机制**：类似 DAO 治理，多数 Agent 同意即通过
- **信誉权重**：历史表现好的 Agent 投票权重更高
- **人机协作**：分歧超过阈值时，升级到人类决策

这是一个开放问题——Google DeepMind 和 OpenAI 都在研究中。

## 面试痛点与核心逻辑

**Q: 多 Agent 和单 Agent 的区别？**
- CrewAI: 角色分工 + 任务流水线，适合预定义流程（研究 -> 交易 -> 监控）
- AutoGen: 对话协作，适合需要讨论和迭代的复杂问题
- Swarm: 轻量 handoff，适合 Agent 间灵活切换和路由

**Q: 多 Agent 系统的 Web3 特殊挑战？**
- 确定性：交易执行必须是确定性的（非 LLM 随机生成）
- 验证：Agent 输出需要链上可验证（ZK 或 optimistic）
- 经济激励：Agent 需要为自己挣 gas 费
- 安全：Agent 间通信需要防篡改

**Q: Agent 经济的未来？**
- Agent-to-Agent 市场：Agent 可以买卖计算、数据、API 访问
- Agent DAO：多个 Agent 组成 DAO，共享金库和治理
- 自主 Agent 协议：Agent 发现机会 -> 众筹 -> 执行 -> 分润的全自动化流程

**核心逻辑**：多 Agent = 分工 + 协作 + 经济激励——Web3 的天然优势（支付、验证、合约）让它成为 Agent 经济的理想基础设施。

## 参考资料

- [CrewAI 文档](https://docs.crewai.com/) — 多 AI Agent 协作框架
- [AutoGen (Microsoft)](https://microsoft.github.io/autogen/) — 微软多智能体对话框架
- [MetaGPT 文档](https://docs.deepwisdom.ai/) — 多 Agent 软件工程框架
- [LangGraph 文档](https://langchain-ai.github.io/langgraph/) — 有状态多 Agent 应用框架
- [Swarm (OpenAI)](https://github.com/openai/swarm) — OpenAI 多 Agent 编排实验框架
- [Fetch.ai uAgents](https://docs.fetch.ai/uagents/) — 去中心化多 Agent 系统框架
