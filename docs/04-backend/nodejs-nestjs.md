# Node.js / NestJS 后端架构

## 背景与痛点

在 Web3 后端开发中，Node.js 凭借其事件驱动和非阻塞 I/O 模型成为链上数据交互的首选运行时。然而裸用 Express/Koa 在项目规模增长时会遇到以下痛点：

1. **架构混乱**：缺乏强制性分层，Controller 里写 SQL、Service 里处理 HTTP 请求的"面条代码"随处可见。
2. **依赖注入缺失**：测试时无法轻松 mock 外部服务（RPC Provider、IPFS 节点），导致单元测试覆盖率极低。
3. **生命周期管理失控**：模块初始化顺序不可控——数据库连接池可能在路由注册前还未就绪，导致启动后第一批请求全崩。
4. **横切关注点散落**：日志、鉴权、验证逻辑散落在各个路由文件中，改了鉴权策略要翻遍整个项目。

NestJS 通过 TypeScript + 装饰器 + 模块化架构解决了上述问题，其设计思想借鉴了 Angular 和 Spring，天然适合构建企业级 Web3 后端。

## 核心模块（含Demo代码）

### Controller — 路由与参数校验

```typescript
// nft.controller.ts
import { Controller, Get, Param, Query, UseGuards, ParseIntPipe } from '@nestjs/common';
import { NftService } from './nft.service';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';

@Controller('nft')
export class NftController {
  constructor(private readonly nftService: NftService) {}

  @Get(':tokenId')
  @UseGuards(JwtAuthGuard)
  async getNftMetadata(
    @Param('tokenId', ParseIntPipe) tokenId: number,
    @Query('chainId') chainId: string,
  ) {
    return this.nftService.fetchMetadata(tokenId, chainId);
  }
}
```

**关键点**：`ParseIntPipe` 在参数进入 Service 前完成校验，不合规直接返回 400，避免无效请求穿透到 RPC 调用层。

### Provider — 依赖注入与异步工厂

```typescript
// ethers.provider.ts
import { Provider } from '@nestjs/common';
import { ethers } from 'ethers';

export const RPC_PROVIDER = 'RPC_PROVIDER';

export const rpcProviderFactory: Provider = {
  provide: RPC_PROVIDER,
  useFactory: async () => {
    const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
    await provider.getBlockNumber(); // 启动时验证 RPC 连通性
    return provider;
  },
};
```

使用 `useFactory` + `async`，NestJS 会等待 Provider 就绪后才启动 HTTP 监听，彻底避免了数据库/RPC 连接延迟导致的冷启动崩溃。

### Module — 领域模块化

```typescript
// nft.module.ts
import { Module } from '@nestjs/common';
import { NftController } from './nft.controller';
import { NftService } from './nft.service';
import { rpcProviderFactory } from '../common/rpc.provider';

@Module({
  controllers: [NftController],
  providers: [NftService, rpcProviderFactory],
  exports: [NftService], // 其他模块可注入
})
export class NftModule {}
```

按领域（NFT、DeFi、Auth）划分 Module，每个 Module 内聚 Controller + Service + Provider，做到高内聚低耦合。

### Guard — 鉴权守卫

```typescript
// jwt-auth.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { ethers } from 'ethers';

@Injectable()
export class SiweGuard implements CanActivate {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const { message, signature } = request.body;
    const recovered = ethers.verifyMessage(message, signature);
    request.user = { address: recovered };
    return !!recovered;
  }
}
```

SIWE（Sign-In with Ethereum）守卫验证签名后把 `address` 挂载到 `request.user`，后续 Service 层直接取用，无需重复验签。

### Pipe — 数据校验与转换

```typescript
// parse-address.pipe.ts
import { PipeTransform, Injectable, BadRequestException } from '@nestjs/common';
import { ethers } from 'ethers';

@Injectable()
export class ParseAddressPipe implements PipeTransform {
  transform(value: string) {
    if (!ethers.isAddress(value)) {
      throw new BadRequestException(`Invalid Ethereum address: ${value}`);
    }
    return ethers.getAddress(value); // checksum 规范化
  }
}
```

自定义 Pipe 将地址校验统一为一行装饰器，所有涉及地址的接口直接复用。

### Interceptor — 响应格式化与缓存

```typescript
// cache.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable, of } from 'rxjs';
import { tap } from 'rxjs/operators';
import { Cache } from 'cache-manager';

@Injectable()
export class CacheInterceptor implements NestInterceptor {
  constructor(private cacheManager: Cache) {}
  
  async intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const key = context.switchToHttp().getRequest().url;
    const cached = await this.cacheManager.get(key);
    if (cached) return of(cached); // 缓存命中，直接返回
    return next.handle().pipe(
      tap(data => this.cacheManager.set(key, data, 30000)), // 30s TTL
    );
  }
}
```

## 核心原理

### NestJS 请求生命周期：管道式拦截链

NestJS 的架构核心是**洋葱模型拦截链**：每个请求依次穿过 Middleware → Guard → Interceptor(before) → Pipe → Controller → Service → Interceptor(after) → Exception Filter。理解其原理需要从三个层面看：

**第 1 层：IoC 容器与依赖注入**

NestJS 在启动时扫描所有 `@Module` 装饰器，递归构建**模块依赖图**。每个 Provider 通过构造函数声明其依赖，NestJS 的 `Injector` 在运行时按拓扑序实例化并注入。这个容器本质是一个**懒初始化单例注册表**，直到第一个请求到达时，整个依赖树才完全实例化。

**第 2 层：请求级作用域 (Scope.REQUEST)**

默认所有 Provider 是单例。当声明 `@Injectable({ scope: Scope.REQUEST })` 时，NestJS 为每个 HTTP 请求创建独立的 DI 子容器。这允许 Provider 携带请求上下文（如 user address），但也引入性能开销——每次请求都走全新的实例化路径。

**第 3 层：拦截器洋葱模型**

```mermaid
sequenceDiagram
    participant MW as Middleware
    participant G as Guard
    participant I as Interceptor
    participant P as Pipe
    participant C as Controller
    participant S as Service
    participant EF as Exception Filter

    MW->>G: next()
    G->>I: canActivate() ✓
    I->>P: handle() → before
    P->>C: transform() ✓
    C->>S: call service
    S-->>C: result
    C-->>I: return
    I-->>I: after / rxjs pipe
    I-->>MW: response
    Note over I,EF: Exception thrown at any layer<br/>bubbles out to Exception Filter
```

> 关键点：Guard 返回 `false` 直接返回 403，Pipe 抛出异常被 Exception Filter 捕获；Interceptor 通过 RxJS `pipe()` 操作符在响应返回前做最后一次转换。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| NestJS 的请求生命周期？ | Middleware → Guard → Interceptor(before) → Pipe → Controller → Service → Interceptor(after) → Exception Filter |
| 如何实现请求级作用域的 Provider？ | `@Injectable({ scope: Scope.REQUEST })`，每次请求创建新实例，适合携带请求上下文（如 user address） |
| 如何处理链上 RPC 故障转移？ | 使用 `@Injectable()` Provider 封装 ethers `FallbackProvider`，多个 RPC URL 按优先级排列，自动切换 |
| NestJS 如何进行异步任务调度？ | 结合 `@nestjs/bull` 和 Redis，通过 `@Processor('events')` 装饰器定义 Job Consumer，适合链上事件扫块 |
| 模块间循环依赖怎么解决？ | `@Inject(forwardRef(() => OtherModule))` 打破循环；根本上应通过提取公共 Module 或事件总线来解耦 |
| TypeORM vs Prisma 在 Web3 场景的选择？ | TypeORM 的 Active Record 模式适合快速原型；Prisma 的类型安全和 Migration 更适合生产环境，且其 JSONB 查询更直观 |
| 如何防御 RPC 请求风暴？ | Controller 层用 `@UseInterceptors(CacheInterceptor)` + Guard 层速率限制（`@nestjs/throttler`），Service 层对 `getLogs` 做批量合并请求（DataLoader 模式） |

## 参考资料

- [Node.js 官方文档](https://nodejs.org/en/docs/) — Node.js 运行时官方文档，异步 I/O 与事件循环详解
- [NestJS 官方文档](https://docs.nestjs.com/) — NestJS 服务端框架完整指南，模块/装饰器/依赖注入
- [ethers.js v6 文档](https://docs.ethers.org/v6/) — 以太坊 JavaScript 库，RPC Provider、合约交互
- [TypeORM 文档](https://typeorm.io/) — TypeScript ORM，Active Record 与 Data Mapper 模式
- [Prisma 文档](https://www.prisma.io/docs) — 新一代 Node.js ORM，类型安全与 Migration
- [RxJS 官方指南](https://rxjs.dev/guide/overview) — NestJS 底层使用的响应式编程库
- [@nestjs/bull 文档](https://docs.nestjs.com/techniques/queues) — NestJS 中基于 Bull + Redis 的任务队列集成
