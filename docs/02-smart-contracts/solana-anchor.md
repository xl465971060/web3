# Solana + Anchor：账户模型、PDA、CPI 跨程序调用

## 背景与痛点

Solana 与以太坊的编程模型有本质区别：以太坊的合约代码和状态耦合在一起（合约地址对应合约 storage），Solana 采用**程序-账户分离**模型——程序是无状态的（代码只包含逻辑），所有状态存储在独立的数据账户中，由程序通过 `owner` 字段管理。

这种设计的优势是**无冲突并行执行**：Sealevel 运行时通过分析每笔交易的读写账户集合，可以并行执行没有重叠的交易。但代价是开发者的心智模型完全不同：

- 以太坊开发者习惯 `contract.storage[addr]` 的直接映射，Solana 需要手动管理账户的序列化/反序列化
- Solana 没有"合约余额"概念——每个账户有自己的 lamports，程序不持有 SOL
- PDA（程序派生地址）允许程序"拥有"一个地址而不需要私钥——这是 Solana 的确定性地址生成机制
- CPI（跨程序调用）类似 EVM 的 CALL，但需要传入所有涉及的账户上下文

Anchor 框架对 Solana 的意义类似 OpenZeppelin + Foundry 对以太坊：提供 Rust 宏驱动的声明式开发体验，隐藏了账户反序列化、签名检查、账户约束验证的 boilerplate。

## 核心模块

### 1. 账户模型（Account Model）

```rust
use anchor_lang::prelude::*;

// 数据账户：存储合约状态
#[account]  // Anchor 宏自动实现序列化/反序列化
pub struct Counter {
    pub count: u64,       // 8 bytes
    pub authority: Pubkey, // 32 bytes
    pub bump: u8,          // 1 byte (PDA bump seed)
}
// 总大小: 8 + 32 + 1 = 41 bytes (+8 bytes Anchor discriminator = 49)

// init 时需要预分配空间
// Anchor 自动计算空间，也可手动指定
#[derive(Accounts)]
pub struct Initialize<'info> {
    #[account(init, payer = user, space = 8 + 49)]
    pub counter: Account<'info, Counter>,
    #[account(mut)]
    pub user: Signer<'info>,
    pub system_program: Program<'info, System>,
}
```

```rust
// 账户的关键属性
// owner: 哪个程序可以修改此账户
// executable: 是否为程序（合约代码）
// lamports: SOL 余额（1 SOL = 10^9 lamports）
// data: 序列化的状态数据
// rent_epoch: 免租金时代（现在已废弃，只需存储足够的 lamports 免除租金）

// 通过 CLI 查看账户
// solana account <ADDRESS>
```

### 2. PDA（程序派生地址）

```rust
// PDA = 程序可控制的确定性地址，无需私钥
// 公式: PDA = hash(program_id + seeds + bump)
// bump 确保 PDA 不在 ed25519 曲线上（不能有对应私钥）

#[derive(Accounts)]
#[instruction(seed: String)]
pub struct CreatePda<'info> {
    #[account(
        init,
        payer = user,
        space = 8 + 41,
        seeds = [b"counter", user.key().as_ref(), seed.as_bytes()],
        bump
    )]
    pub counter: Account<'info, Counter>,
    #[account(mut)]
    pub user: Signer<'info>,
    pub system_program: Program<'info, System>,
}

// PDA 签名：程序在 CPI 中可以为 PDA "签名"
// 通过 invoke_signed 传入 seeds 和 bump 来证明程序拥有此 PDA
pub fn increment(ctx: Context<Increment>) -> Result<()> {
    let counter = &mut ctx.accounts.counter;
    counter.count += 1;
    Ok(())
}
// Anchor 自动处理 bump 和 seeds 验证，无需手动 invoke_signed
```

### 3. CPI（跨程序调用）

```rust
// CPI: 一个程序调用另一个程序的指令
use anchor_lang::system_program;

// 示例：在自定义程序中转账 SOL
pub fn transfer_sol(ctx: Context<TransferSol>, amount: u64) -> Result<()> {
    let cpi_context = CpiContext::new(
        ctx.accounts.system_program.to_account_info(),
        system_program::Transfer {
            from: ctx.accounts.payer.to_account_info(),
            to: ctx.accounts.recipient.to_account_info(),
        },
    );
    system_program::transfer(cpi_context, amount)?;
    Ok(())
}

#[derive(Accounts)]
pub struct TransferSol<'info> {
    #[account(mut)]
    pub payer: Signer<'info>,
    /// CHECK: 接受方可能是普通钱包或 PDA
    #[account(mut)]
    pub recipient: AccountInfo<'info>,
    pub system_program: Program<'info, System>,
}

// PDA 的 CPI 签名
pub fn pda_transfer(ctx: Context<PdaTransfer>, amount: u64) -> Result<()> {
    let seeds = &[b"vault", ctx.accounts.authority.key().as_ref(), &[ctx.accounts.vault.bump]];
    let signer = &[&seeds[..]];

    let cpi_context = CpiContext::new_with_signer(
        ctx.accounts.system_program.to_account_info(),
        system_program::Transfer {
            from: ctx.accounts.vault.to_account_info(),
            to: ctx.accounts.recipient.to_account_info(),
        },
        signer,
    );
    system_program::transfer(cpi_context, amount)?;
    Ok(())
}
```

### 4. Anchor 测试框架

```typescript
// tests/counter.ts
import * as anchor from "@coral-xyz/anchor";
import { Program } from "@coral-xyz/anchor";
import { Counter } from "../target/types/counter";
import { assert } from "chai";

describe("counter", () => {
  const provider = anchor.AnchorProvider.env();
  anchor.setProvider(provider);
  const program = anchor.workspace.Counter as Program<Counter>;

  it("initializes counter", async () => {
    // 派生 PDA
    const [counterPda] = anchor.web3.PublicKey.findProgramAddressSync(
      [Buffer.from("counter"), provider.wallet.publicKey.toBuffer()],
      program.programId
    );

    await program.methods
      .initialize()
      .accounts({ counter: counterPda })
      .rpc();

    const counter = await program.account.counter.fetch(counterPda);
    assert.equal(counter.count.toNumber(), 0);
  });

  it("increments counter", async () => {
    const [counterPda] = anchor.web3.PublicKey.findProgramAddressSync(
      [Buffer.from("counter"), provider.wallet.publicKey.toBuffer()],
      program.programId
    );

    await program.methods.increment().accounts({ counter: counterPda }).rpc();

    const counter = await program.account.counter.fetch(counterPda);
    assert.equal(counter.count.toNumber(), 1);
  });
});
```

### 5. Solana 程序部署与升级

```bash
# 构建 BPF 字节码
anchor build
# 输出: target/deploy/<program>.so

# 部署到 devnet
anchor deploy --provider.cluster devnet

# 升级程序（BPF 可升级程序，Buffer + SetAuthority）
solana program deploy \
  --program-id <PROGRAM_ID> \
  --keypair <UPGRADE_AUTHORITY>.json \
  target/deploy/<program>.so

# 关闭程序（回收 lamports）
solana program close <PROGRAM_ID>

# 程序大小限制：
# - BPF 可升级：无限制（分批加载）
# - 普通 BPF：限制取决于功能集
```

## 核心原理

### Solana 的并行执行引擎：Sealevel 的无冲突调度

Solana 的程序执行效率源于 Sealevel——一个基于**乐观并发控制**的并行执行引擎。其核心算法：

```
输入：一笔交易 batch，每笔交易声明其读写账户集合
输出：确定性的执行顺序和结果

1. 构建账户依赖图：
   - 节点 = 账户
   - 边 = 交易 T 读写账户 A → 所有后续读写 A 的交易必须在 T 之后执行

2. 拓扑排序 → 找出所有无依赖的交易（可并行执行的组）

3. 乐观并发执行：
   - 无读写冲突的交易 → 并行执行 ✓
   - 潜在冲突的交易 → 顺序执行
```

```mermaid
graph LR
    subgraph Tx1["Tx1: Swap USDC→SOL"]
        R1A["read: USDC account"]
        W1A["write: USDC account"]
        R1B["read: SOL account"]
        W1B["write: SOL account"]
    end
    
    subgraph Tx2["Tx2: Transfer SOL"]
        R2A["read: SOL account"]
        W2A["write: SOL account"]
    end
    
    subgraph Tx3["Tx3: Mint NFT"]
        R3A["read: NFT program"]
        W3A["write: NFT account"]
    end
    
    R1B -.->|冲突!<br/>都操作 SOL| W2A
    Tx1 -->|必须顺序| Tx2
    Tx3 -->|并行 ✓| Tx1
    Tx3 -->|并行 ✓| Tx2
    
    style Tx3 fill:#4ade80,color:#000
```

与以太坊的本质区别：以太坊 EVM 单线程顺序执行所有交易（因为 storage 的全局性质），Solana 通过预声明账户集合将冲突检测前置到执行前。这种设计的代价是：开发者必须正确声明所有读写账户——遗漏会导致运行时错误。

### PDA 的椭圆曲线排除算法

PDA（Program Derived Address）的核心密码学原理是**确保地址不在 ed25519 曲线上**：

```
PDA = findProgramAddress(seeds, program_id):
    for bump in (255 to 0, step -1):
        hash = SHA256(seeds + program_id + [bump])
        if is_on_curve(hash):  # 在 ed25519 曲线上 → 不安全（有对应私钥）
            continue
        return (hash, bump)    # 不在曲线上 → 安全（无对应私钥）
```

"在曲线上"意味着存在私钥 `d` 使得 `d × G = point`——如果 PDA 在曲线上，攻击者可以通过椭圆曲线离散对数（虽然计算上不可行，但理论上存在）计算出私钥，然后用此私钥签名交易盗取 PDA 中的资产。通过迭代 bump seed，Solana 确保 PDA 从密码学上不可能有对应私钥。

### Anchor 的 #account 宏与 discriminator 验证

Anchor 的 `#[account]` 宏生成的 8 字节 discriminator 不只是"类型标签"，而是**防止账户类型混淆攻击**的密码学安全机制：

```
discriminator = SHA256("account:Counter")[0..8]
```

当合约反序列化一个账户时，Anchor 首先读取前 8 字节，与期望的 discriminator 比较：
- 匹配 → 按 Counter 的布局反序列化
- 不匹配 → reject（恐慌/错误码）

攻击场景：攻击者传入一个与 Counter 大小相同但类型不同的账户（如 `Vault` 也有相同的 `pubkey` 字段布局），没有 discriminator 时会被错误地反序列化为 Counter，导致逻辑混乱。

## 面试痛点与核心逻辑

### Q1: Solana 的账户模型与以太坊的 storage 模型有什么本质区别？

**核心逻辑**：以太坊的每个合约有一个全局的 `mapping(address => mapping(bytes32 => bytes32))` 存储（每个 slot 独立）。Solana 的每个账户有独立的 `data` 字段（最大 10MB），合约（程序）通过 `owner` 标记"拥有"哪些数据账户。关键结果：Solana 的交易必须预先声明所有涉及的读写账户，这使得 Sealevel 能并发执行无冲突的交易，而以太坊的 EVM 只能单线程顺序执行。

### Q2: PDA 的 bump seed 是什么？为什么要用 bump？

**核心逻辑**：PDA 的生成公式是 `hash(program_id + seeds + bump)`，目标地址必须在 ed25519 椭圆曲线之外（不能有对应私钥，否则有人拥有此地址的私钥可签名交易）。bump 是一个 `uint8`（0-255），通过不断尝试不同的 bump 值（通常从 255 递减）直到找到第一个 off-curve 的地址。`findProgramAddressSync` 内部就是做这个暴力搜索。bump 被称为"规范的 bump"（canonical bump）。

### Q3: CPI 与以太坊的 CALL/DELEGATECALL 的区别？

**核心逻辑**：CPI 不切换 context——被调用的程序和调用方共享同一笔交易。所有账户信息必须显式传入，签名验证由运行时处理。CPI 的关键安全约束：(1) 递归深度最大 4 层（防止栈溢出）; (2) 被调用程序的账户也必须由调用方传入——Solana 要求所有操作引用的账户都在交易中显式声明。

### Q4: Anchor 的 `#[account]` 宏做了什么？

**核心逻辑**：`#[account]` 宏自动为结构体实现 `AccountSerialize`、`AccountDeserialize`、`Owner` trait。它还会生成一个 8 字节的 discriminator = `sha256("account:<StructName>")[..8]`，在反序列化时校验账户类型。这防止了账户类型混淆攻击——攻击者传入一个相同大小的不同账户类型，Anchor 通过 discriminator 拒绝。

### Q5: Solana 的租金（rent）和账户创建的 lamports 要求？

**核心逻辑**：Solana 的每个账户必须存储至少 2 年的租金（约占数据大小的 lamports）。实际上，只要账户存储 ≥2 年租金的 lamports 就永久免租金（rent-exempt）。创建数据账户的 init 指令会计算 rent-exempt 所需的 lamports 并从 payer 扣除。CLI 中 `solana rent <SIZE>` 可查询所需 lamports。以太坊没有持续存储成本概念——这是 Solana 状态膨胀管理的核心机制。

## 参考资料

- [Anchor Documentation](https://www.anchor-lang.com/) — Anchor 框架官方文档
- [Solana Documentation](https://docs.solana.com/) — Solana 官方开发者文档
- [Anchor Book](https://book.anchor-lang.com/) — Anchor 完整教程（Program Derived Address、CPI、测试）
- [Solana Cookbook](https://solanacookbook.com/) — Solana 开发常见场景代码示例集
- [Solana Runtime and Sealevel](https://docs.solana.com/developing/programming-model/runtime) — Sealevel 并行执行引擎说明
- [Neodyme PDA Security Guide](https://neodyme.io/en/blog/solana_anchor_pda/) — PDA bump seed 安全深入分析
- [Solana Program Library (SPL)](https://spl.solana.com/) — SPL Token、Associated Token Account 等官方程序库
