# API 鉴权（JWT / OAuth2.0 / SIWE）

## 背景与痛点

Web3 后端同时服务于传统用户（邮箱/手机注册）和链上用户（钱包签名登录），鉴权体系需要兼容两种范式。常见痛点包括：

1. **JWT 安全管理**：Access Token 泄漏后无法主动撤销（无状态设计的代价），Refresh Token 存储和轮换策略不当反而增加攻击面。
2. **OAuth2.0 流程复杂**：四种授权模式（Authorization Code / Implicit / Password / Client Credentials）容易选错，PKCE 扩展的引入增加了实现难度。
3. **SIWE（Sign-In with Ethereum）签名重放**：同一签名可被多次用于登录，缺乏 nonce 机制和非对称加密理解不足导致安全隐患。
4. **多链地址管理**：同一用户在不同 EVM 链上地址不同（或相同），如何关联身份和资产？
5. **权限模型的粒度**：简单的 `isAdmin` bool 无法满足 DeFi 协议中"仅合约 owner 可调"、"仅白名单地址可 mint"等细粒度需求。

## 核心模块（含Demo代码）

### JWT — Access + Refresh Token 双 Token 模式

```typescript
// jwt.service.ts
import jwt from 'jsonwebtoken';
import crypto from 'crypto';
import { redis } from './redis';

const ACCESS_SECRET = process.env.JWT_ACCESS_SECRET!;
const REFRESH_SECRET = process.env.JWT_REFRESH_SECRET!; // 不同的密钥

export function generateTokens(userId: string) {
  const accessToken = jwt.sign(
    { sub: userId, type: 'access' },
    ACCESS_SECRET,
    { expiresIn: '15m' } // 短有效期
  );

  const refreshToken = jwt.sign(
    { sub: userId, type: 'refresh', jti: crypto.randomUUID() },
    REFRESH_SECRET,
    { expiresIn: '7d' }
  );

  // 将 refresh token 的 jti 存入 Redis（7 天 TTL）
  redis.setex(`refresh:${userId}:${refreshToken}`, 604800, '1');

  return { accessToken, refreshToken };
}

export async function refreshAccess(refreshToken: string) {
  const payload = jwt.verify(refreshToken, REFRESH_SECRET) as JwtPayload;
  
  // 检查是否在 Redis 白名单中（防止已撤销的 token 续期）
  const exists = await redis.exists(`refresh:${payload.sub}:${refreshToken}`);
  if (!exists) throw new UnauthorizedError('Refresh token revoked');

  // 轮换 refresh token（旧 token 失效）
  await redis.del(`refresh:${payload.sub}:${refreshToken}`);
  return generateTokens(payload.sub);
}

// 登出：清除所有 refresh token
export async function logout(userId: string) {
  const keys = await redis.keys(`refresh:${userId}:*`);
  if (keys.length > 0) await redis.del(keys);
}
```

**为什么 Access Token 不存 Redis？** JWT 的无状态特性意味着每次请求不需要查 Redis，减少延迟。撤销通过短 TTL（15 分钟）实现，Redis 只管理长生命周期的 Refresh Token。

### SIWE — 钱包签名登录

```typescript
// siwe.service.ts
import { SiweMessage } from 'siwe';
import { ethers } from 'ethers';
import { redis } from './redis';

export async function generateSiweNonce(): Promise<string> {
  const nonce = crypto.randomBytes(32).toString('hex');
  await redis.setex(`siwe:nonce:${nonce}`, 300, '1'); // 5 分钟过期
  return nonce;
}

export async function verifySiweLogin(
  message: string,
  signature: string
): Promise<{ address: string; chainId: number }> {
  const siweMessage = new SiweMessage(JSON.parse(message));

  // 1. 验证 nonce 未被使用（防重放）
  const nonceUsed = await redis.exists(`siwe:nonce:${siweMessage.nonce}`);
  if (!nonceUsed) throw new Error('Nonce expired or already used');

  // 2. 验证签名
  await siweMessage.verify({ signature });

  // 3. 标记 nonce 已使用
  await redis.del(`siwe:nonce:${siweMessage.nonce}`);

  // 4. 返回用户信息
  return {
    address: ethers.getAddress(siweMessage.address), // checksum
    chainId: siweMessage.chainId,
  };
}

// SIWE 消息格式
export function buildSiweMessage(
  address: string,
  chainId: number,
  nonce: string,
  domain: string,
  uri: string
): string {
  return new SiweMessage({
    domain,
    address,
    statement: 'Sign in to Web3 Knowledge Base',
    uri,
    version: '1',
    chainId,
    nonce,
    issuedAt: new Date().toISOString(),
  }).prepareMessage();
}
```

**SIWE 的核心安全机制**：
- **domain**：签名绑定域名，防止跨站重放
- **nonce**：一次性随机数，服务端生成并验证
- **issuedAt/expirationTime**：时间窗口限制签名的有效期
- **statement**：用户可见的声明文字，钱包会展示给用户确认

### OAuth2.0 — GitHub/Discord OAuth 集成

```typescript
// oauth.controller.ts
@Controller('auth')
export class OAuthController {
  @Get('github/callback')
  async githubCallback(@Query('code') code: string, @Res() res: Response) {
    // 1. 用 code 换 access_token
    const tokenRes = await axios.post(
      'https://github.com/login/oauth/access_token',
      {
        client_id: process.env.GITHUB_CLIENT_ID,
        client_secret: process.env.GITHUB_CLIENT_SECRET,
        code,
      },
      { headers: { Accept: 'application/json' } }
    );

    // 2. 用 access_token 获取用户信息
    const userRes = await axios.get('https://api.github.com/user', {
      headers: { Authorization: `Bearer ${tokenRes.data.access_token}` }
    });

    // 3. 关联或创建本地用户
    const user = await upsertUserByGithub(userRes.data);

    // 4. 生成 JWT
    const tokens = generateTokens(user.id);
    res.redirect(`/auth/callback?access=${tokens.accessToken}&refresh=${tokens.refreshToken}`);
  }
}
```

### 权限守卫 — 基于属性的访问控制

```typescript
// roles.guard.ts
export enum Permission {
  ADMIN = 'admin',
  CONTRACT_OWNER = 'contract:owner',
  WHITELIST_MINT = 'nft:mint',
}

@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const required = this.reflector.get<Permission[]>(
      'permissions',
      context.getHandler(),
    );
    if (!required) return true;

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    // 查询用户权限（可从 DB 或合约查询）
    const userPermissions = await this.getUserPermissions(user.address);
    return required.every(p => userPermissions.includes(p));
  }

  private async getUserPermissions(address: string): Promise<Permission[]> {
    const perms: Permission[] = [];
    const user = await db.user.findUnique({ where: { address } });

    if (user?.role === 'admin') perms.push(Permission.ADMIN);

    // 链上查询：是否为合约 owner
    const contract = new ethers.Contract(CONTRACT_ADDR, ['function owner() view returns (address)'], provider);
    const owner = await contract.owner();
    if (owner.toLowerCase() === address.toLowerCase()) {
      perms.push(Permission.CONTRACT_OWNER);
    }

    return perms;
  }
}

// 使用：一行装饰器声明权限要求
@Get('admin/mint')
@SetMetadata('permissions', [Permission.CONTRACT_OWNER])
@UseGuards(PermissionsGuard)
async adminMint() { ... }
```

## 核心原理

### JWT 签名验证链：无状态认证的数学基础

JWT 的核心原理是**数字签名实现了信任传递**——服务端不需要存储任何会话状态，仅凭签名即可验证 token 未被篡改。

**第 1 层：JWT 三段式结构**

```
Header.Payload.Signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIweC4uLiJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

- **Header**：算法（HS256/RS256/ES256）和类型（JWT）
- **Payload**：Claims（sub, exp, iat, custom claims）
- **Signature**：`HMAC-SHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)`

关键点：Payload 是 Base64 编码，**不是加密**——任何人都可以解码读取内容。因此永远不要将敏感信息放入 JWT Payload。

**第 2 层：Refresh Token 旋转 (Rotation)**

Access Token 短期有效（15 分钟），Refresh Token 长期有效（7 天）。旋转机制的核心：每次用 Refresh Token 换新 Access Token 时，同时签发新的 Refresh Token 并**立即废弃旧的**。如果旧的 Refresh Token 被窃取且攻击者先用了一次，合法用户的下次续期会因为旧 token 已被标记为 used 而失败——这是**被动泄露检测**。

**第 3 层：SIWE (Sign-In with Ethereum) 的签名验证流程**

```mermaid
sequenceDiagram
    participant User as 👤 用户钱包
    participant Frontend as 🌐 前端
    participant Backend as 🖥️ 后端
    participant Redis as 📦 Redis

    Frontend->>Backend: GET /api/auth/nonce
    Backend->>Backend: 生成随机 nonce (uuid/randomBytes)
    Backend->>Redis: SET nonce:{random} = 未使用, EX 300
    Backend-->>Frontend: { nonce: "abc123", message: "Sign this..." }

    Frontend->>User: 弹出钱包签名请求
    Note over User: EIP-4361 标准消息格式<br/>包含 domain, address, nonce,<br/>chainId, issuedAt
    
    User-->>Frontend: 返回签名 (0x...)
    Frontend->>Backend: POST /api/auth/verify { message, signature }
    Backend->>Backend: ethers.verifyMessage(message, signature)
    Note over Backend: 恢复出 signer address
    
    Backend->>Redis: EXISTS nonce:abc123
    Redis-->>Backend: 存在且未使用
    Backend->>Redis: DEL nonce:abc123
    Note over Redis: 立即删除防止重放攻击
    
    Backend->>Backend: 签发 JWT (sub=address, exp=15min)
    Backend->>Backend: 签发 Refresh Token (exp=7d)
    Backend-->>Frontend: { accessToken, refreshToken, user }
```

> SIWE 的 nonce 必须存储在 Redis 中——因为无状态 JWT 无法验证 nonce 是否已被使用。nonce 一旦被消费立即删除，同时 5 分钟 TTL 兜底。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| JWT vs Session 如何选择？ | JWT 适合微服务和跨域场景（无状态、水平扩展）、移动端（无需 cookie）；Session 适合传统 MVC（服务端可主动踢人、存储压力小） |
| Refresh Token 轮换的意义？ | 每次使用 refresh token 后签发新的 refresh token 并废弃旧的——如果旧 token 被窃取且攻击者先用了，合法用户的下次续期会失败从而感知泄露 |
| SIWE 的 nonce 为什么存 Redis？ | 防止签名重放：同一签名不能用于多次登录；nonce 一旦使用立即删除，5 分钟过期兜底 |
| OAuth2.0 PKCE 为什么需要？ | 移动端和 SPA 无法安全存储 client_secret，PKCE 用 code_challenge/code_verifier 替代 secret，防止授权码拦截攻击 |
| 多链同地址 vs 多链不同地址的身份关联？ | 同地址（EVM 兼容链）：用 SIWE 的 chainId 区分；不同地址：用户手动关联（签名证明多地址所有权），后端维护 address 映射表 |
| 如何实现 API Key 鉴权？ | HMAC 签名（API Key + Secret）或非对称签名（用户用私钥签名请求）；服务端验证签名并检查 nonce + timestamp 防重放 |

## 参考资料

- [JWT 官方介绍](https://jwt.io/introduction) — JSON Web Token 结构、签名与调试
- [RFC 7519 — JWT](https://datatracker.ietf.org/doc/html/rfc7519) — JSON Web Token 标准规范
- [EIP-4361: Sign-In with Ethereum](https://eips.ethereum.org/EIPS/eip-4361) — SIWE 标准，链上身份认证
- [OAuth 2.0 规范](https://oauth.net/2/) — 授权框架与 Grant Types
- [RFC 7636 — PKCE](https://datatracker.ietf.org/doc/html/rfc7636) — OAuth 公共客户端代码交换证明
- [RFC 6749 — OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749) — OAuth 2.0 核心规范
