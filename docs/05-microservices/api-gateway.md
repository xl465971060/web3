# API 网关（Kong / APISIX）

## 背景与痛点

API 网关是微服务架构的"前门"，负责统一鉴权、限流、路由、日志。没有网关时，每个微服务都要自己实现这些横切关注点，导致：

1. **鉴权代码重复**：10 个微服务，10 套 JWT 验证逻辑，任何一个更新都可能遗漏。
2. **限流不统一**：有的服务用 Redis 限流，有的用内存计数——攻击者总能找到最薄弱的入口。
3. **跨域处理散落**：CORS 配置散落在各个 Nginx 配置中，新增一个服务要改 5 处。
4. **API 版本管理混乱**：`/v1/users` 和 `/v2/users` 共存，路由规则变成意大利面条。
5. **日志格式不统一**：每个服务用自己的日志格式，排查问题时需要拼接多个日志源。

## 核心模块（含Demo代码）

### Kong — 插件化 API 网关

```bash
# 通过 Kong Admin API 配置路由和插件
# 1. 创建 Service
curl -X POST http://localhost:8001/services \
  -d name=event-indexer \
  -d url=http://event-indexer:8080

# 2. 创建 Route
curl -X POST http://localhost:8001/services/event-indexer/routes \
  -d name=events-route \
  -d paths[]=/api/v1/events \
  -d methods[]=GET \
  -d methods[]=POST \
  -d strip_path=false

# 3. 添加 JWT 插件
curl -X POST http://localhost:8001/services/event-indexer/plugins \
  -d name=jwt \
  -d config.claims_to_verify=exp

# 4. 添加 Rate Limiting（每分钟 100 次）
curl -X POST http://localhost:8001/services/event-indexer/plugins \
  -d name=rate-limiting \
  -d config.minute=100 \
  -d config.policy=redis \        # 分布式限流用 Redis
  -d config.redis_host=redis \
  -d config.redis_port=6379

# 5. 添加 CORS
curl -X POST http://localhost:8001/services/event-indexer/plugins \
  -d name=cors \
  -d config.origins=* \
  -d config.methods=GET,POST,PUT,DELETE \
  -d config.headers=Authorization,Content-Type \
  -d config.exposed_headers=X-RateLimit-Remaining
```

### APISIX — 高性能网关

```yaml
# apisix-routes.yaml (声明式配置)
routes:
  - id: event-indexer
    uri: /api/v1/events/*
    upstream:
      type: roundrobin
      nodes:
        "event-indexer-1:8080": 1
        "event-indexer-2:8080": 1
      timeout:
        connect: 3
        send: 10
        read: 10

    plugins:
      # JWT 鉴权
      jwt-auth:
        key: user_key           # JWT 中查哪个 claim
        secret: jwt-secret-key

      # 限流（令牌桶）
      limit-req:
        rate: 100               # 每秒 100 个令牌
        burst: 50               # 突发容量
        key_type: var
        key: http_authorization # 按用户限流
        rejected_code: 429

      # 代理重写
      proxy-rewrite:
        headers:
          set:
            X-Gateway-Request-ID: "$request_id"
            X-User-Address: "$jwt_sub"

      # Prometheus 指标
      prometheus:
        prefer_name: true
```

### 鉴权插件 — 自定义 Lua

```lua
-- kong/plugins/siwe-auth/handler.lua
local BasePlugin = require "kong.plugins.base_plugin"
local ethers = require "resty.ethers"

local SiweHandler = BasePlugin:extend()

function SiweHandler:new()
  SiweHandler.super.new(self, "siwe-auth")
end

function SiweHandler:access(conf)
  SiweHandler.super.access(self)

  -- 从 header 获取签名信息
  local message = kong.request.get_header("X-SIWE-Message")
  local signature = kong.request.get_header("X-SIWE-Signature")

  if not message or not signature then
    return kong.response.exit(401, { error = "Missing SIWE credentials" })
  end

  -- 验证 EIP-4361 签名
  local address, err = ethers.verify_siwe(message, signature, conf.domain)
  if err then
    return kong.response.exit(401, { error = "Invalid signature: " .. err })
  end

  -- 将地址注入上游请求头
  kong.service.request.set_header("X-Authenticated-Address", address)
end

return SiweHandler
```

### 路由策略 — 灰度发布

```yaml
# APISIX 流量分割配置
routes:
  - id: grayscale-release
    uri: /api/v1/events/*
    upstreams:
      - id: stable
        nodes:
          "indexer-v1:8080": 1
        weight: 90  # 90% 流量到稳定版
      - id: canary
        nodes:
          "indexer-v2:8080": 1
        weight: 10  # 10% 流量到金丝雀版

    plugins:
      # 按 header 路由（内部测试）
      - name: traffic-split
        rules:
          - match:
              - vars:
                  - - http_x_canary
                    - "=="
                    - "true"
            weighted_upstreams:
              - upstream_id: canary
                weight: 100
          - match:
              - vars:
                  - - http_x_canary
                    - "!="
                    - "true"
            weighted_upstreams:
              - upstream_id: stable
                weight: 90
              - upstream_id: canary
                weight: 10
```

### 限流插件 — 多维度限流

```lua
-- 多维度限流：全局 + 用户 + IP
-- kong/rate-limiting-advanced
return {
  name = "rate-limiting-advanced",
  config = {
    -- 维度 1：按 IP（防御 DDoS）
    limit = { minute = 500 },       -- 全局每秒
    consumer_groups = {
      -- 维度 2：按用户等级
      {
        name = "free",
        limit = { minute = 100 },
      },
      {
        name = "pro",
        limit = { minute = 1000 },
      },
    },
    -- 维度 3：按接口
    route_limits = {
      ["/api/v1/events/*"] = {
        minute = 300,
      },
      ["/api/v1/admin/*"] = {
        minute = 10,
      },
    },
    -- 限流策略
    policy = "redis",               -- 集群模式用 Redis
    window_type = "sliding",        -- 滑动窗口（更精确）
    retry_after_jitter_max = 1000,  -- 随机抖动防惊群
  },
}
```

## 核心原理

### API 网关的请求路由与插件链

API 网关的核心是**请求管道（Pipeline）**：每个请求依次通过一组有序的插件/中间件，每个阶段可修改请求/响应或短路返回。

**第 1 层：Kong/APISIX 的插件执行顺序**

Kong 的插件执行顺序是固定的：`rewrite → access → response → header_filter → body_filter → log`。理解这个顺序对于鉴权和限流的正确判断至关重要——认证在 `access` 阶段，限流在 `access` 阶段的认证**之后**，这样限流 Key 才能基于已认证的用户身份。

**第 2 层：路由匹配引擎**

APISIX 使用 **Radixtree 路由**，时间复杂度 O(K)（K = URI 长度），与路由数量 N 无关。Kong 传统上使用遍历匹配 O(N)，在 1000+ 路由时差异明显（Radixtree 10μs vs 遍历 1ms）。

**第 3 层：统一认证与信任链**

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant GW as API Gateway
    participant Auth as Auth Service
    participant Svc as 业务服务

    Client->>GW: GET /api/v1/nfts/1<br/>Authorization: Bearer <jwt>
    
    rect rgb(200, 230, 255)
    Note over GW: Rewrite 阶段
    GW->>GW: 路由匹配 (/api/v1/nfts/*)
    end
    
    rect rgb(255, 230, 200)
    Note over GW: Access 阶段
    GW->>GW: JWT 插件验证签名
    Note over GW: 解码 Payload → { sub: "0x...", exp: ... }
    GW->>GW: Rate Limiting 插件<br/>按 sub (address) 限流
    end
    
    rect rgb(200, 255, 200)
    Note over GW: 请求转发
    GW->>Svc: GET /nfts/1<br/>X-Authenticated-Address: 0x...
    Note over Svc: 信任网关注入的身份<br/>不再重复验证 JWT
    Svc-->>GW: { id: 1, name: "Bored Ape #1234" }
    end
    
    rect rgb(230, 200, 255)
    Note over GW: Response / Log 阶段
    GW->>GW: Response Transformer<br/>添加 CORS 头
    GW->>GW: Log 插件<br/>记录到 Kafka/ELK
    end
    
    GW-->>Client: 200 { id: 1, name: "Bored Ape #1234" }
```

> 关键原则：网关是信任边界——上游服务应信任网关注入的身份信息（`X-Authenticated-Address`），而不应再次验证 JWT。这要求网关在 Kubernetes/网络层被保护，外部流量无法绕过网关直接访问上游服务。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Kong vs APISIX 如何选？ | Kong：Lua 生态成熟，插件市场丰富（200+），企业支持好；APISIX：性能更高（Radixtree 路由），支持多语言插件（Go/Java/Python），声明式配置更 GitOps 友好 |
| 网关会成为性能瓶颈吗？ | Proxy 模式有 2-3ms 额外延迟（Kong/APISIX）；使用 Sidecar 模式（Envoy）延迟更低但运维复杂。对于 QPS < 10 万，网关延时可忽略；超过则考虑 Service Mesh |
| 网关如何实现认证统一？ | 网关层验证 JWT/OAuth2/SIWE，验证通过后将用户身份（address/userId）注入请求头（如 X-Authenticated-Address）传入上游，上游信任网关注入的身份 |
| API 版本管理策略？ | URL 路径：`/v1/`, `/v2/`（最直观，但 URL 不 RESTful）；Header：`Accept: application/vnd.api+json;version=2`（最 RESTful，但调试不直观）；Query：`?version=2`（不推荐） |
| 网关的插件执行顺序？ | Kong 的执行顺序：rewrite → access → response → header_filter → body_filter → log；理解顺序对于正确的鉴权和限流判断至关重要 |
| 网关如何做请求聚合？ | Kong 的 `request-transformer` 插件可以合并多个 API 响应；APISIX 的 `batch-requests` 插件支持在网关层组装 GraphQL-like 批量请求 |

## 参考资料

- [Kong Gateway 文档](https://docs.konghq.com/gateway/latest/) — 插件系统、Admin API 与声明式配置
- [Apache APISIX 文档](https://apisix.apache.org/docs/) — 高性能云原生 API 网关
- [Envoy Proxy 文档](https://www.envoyproxy.io/docs) — L7 代理，服务网格数据面
- [Google Cloud API Gateway](https://cloud.google.com/api-gateway/docs) — 全托管 API 网关方案
- [BFF Pattern (Backend for Frontend)](https://samnewman.io/patterns/architectural/bff/) — Sam Newman 的 BFF 模式详解
