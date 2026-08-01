# Docker + K8s

## 技术背景

Web3 后端的运维需求比传统后端更复杂：需要运行全节点（Geth/Erigon）、索引器、Graph Node、API 服务、消息队列、数据库。这些进程互相依赖，手工管理会导致「在我机器上能跑」的经典问题。

**Docker** 将应用和依赖打包成容器，确保一致的运行环境。**Kubernetes（K8s）** 编排这些容器，处理自动扩缩容、服务发现、滚动更新、健康检查。

对于 Web3 项目，`docker-compose` 适合开发和小规模部署（本地节点 + 索引器），K8s 适合生产级多服务部署。

## 解决的痛点

| 痛点 | Docker/K8s 方案 |
|------|----------------|
| 环境不一致 | 容器内环境完全一致 |
| 手动部署易出错 | 声明式配置，版本控制 |
| 单点故障 | K8s 自动重启/迁移 |
| 资源利用率低 | 容器资源共享宿主机 |
| 扩缩容困难 | HPA 自动水平扩缩 |

## 模块与 Demo

### 1. docker-compose 本地开发环境

```yaml
# docker-compose.yml
version: '3.9'

services:
  # ============ 本地以太坊节点 ============
  anvil:
    image: ghcr.io/foundry-rs/foundry:latest
    command: >
      anvil
      --host 0.0.0.0
      --fork-url ${ETH_RPC_URL}
      --fork-block-number 19234000
    ports:
      - "8545:8545"
    volumes:
      - anvil-data:/data

  # ============ 索引器 ============
  indexer:
    build:
      context: ./indexer
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/indexer
      RPC_URL: http://anvil:8545
    depends_on:
      postgres:
        condition: service_healthy
      anvil:
        condition: service_started

  # ============ 数据库 ============
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: indexer
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  # ============ Redis ============
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s

  # ============ Graph Node (可选) ============
  graph-node:
    image: graphprotocol/graph-node:latest
    ports:
      - "8000:8000"
      - "8001:8001"
    environment:
      postgres_host: postgres
      postgres_user: postgres
      postgres_pass: postgres
      postgres_db: graph-node
      ethereum: 'mainnet:http://anvil:8545'
      GRAPH_LOG: info
    depends_on:
      - postgres
      - anvil

volumes:
  anvil-data:
  postgres-data:
```

### 2. Dockerfile 最佳实践

```docker
# Dockerfile — 多阶段构建（Node.js 后端）
# Stage 1: 构建
FROM node:20-alpine AS builder
WORKDIR /app

# 利用 Docker 层缓存
COPY package*.json ./
COPY prisma ./prisma/
RUN npm ci

# 生成 Prisma Client
RUN npx prisma generate

# 构建 TypeScript
COPY tsconfig.json ./
COPY src ./src/
RUN npm run build

# Stage 2: 运行（精简镜像）
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

# 只复制必要文件
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/prisma ./prisma

# 安全：使用非 root 用户
RUN addgroup --system app && adduser --system --ingroup app app
USER app

EXPOSE 3000
CMD ["node", "dist/main.js"]
```

```docker
# Dockerfile — Foundry
FROM ghcr.io/foundry-rs/foundry:latest AS foundry

# 可运行的合约部署容器
FROM debian:bookworm-slim

# 安装 curl 等必要工具
RUN apt-get update && apt-get install -y curl ca-certificates && rm -rf /var/lib/apt/lists/*

COPY --from=foundry /usr/local/bin/forge /usr/local/bin/forge
COPY --from=foundry /usr/local/bin/cast /usr/local/bin/cast

WORKDIR /app
COPY . .

# 可选：在容器启动时自动运行测试或部署脚本
ENTRYPOINT ["forge", "test"]
```

### 3. Kubernetes 部署

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web3-indexer
  labels:
    app: web3-indexer
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web3-indexer
  template:
    metadata:
      labels:
        app: web3-indexer
    spec:
      containers:
        - name: indexer
          image: myregistry/web3-indexer:latest
          ports:
            - containerPort: 3000
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: web3-secrets
                  key: database-url
            - name: RPC_URL
              valueFrom:
                secretKeyRef:
                  name: web3-secrets
                  key: rpc-url
          resources:
            requests:
              memory: "512Mi"
              cpu: "500m"
            limits:
              memory: "1Gi"
              cpu: "1000m"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: web3-indexer
spec:
  selector:
    app: web3-indexer
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
```

```yaml
# k8s/hpa.yaml — 自动扩缩容
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web3-indexer-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web3-indexer
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

### 4. 数据库 StatefulSet

```yaml
# k8s/postgres.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: ssd  # 区块链数据需要快存储

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: web3-secrets
                  key: postgres-password
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
          resources:
            requests:
              memory: "2Gi"
              cpu: "1000m"
            limits:
              memory: "4Gi"
              cpu: "2000m"
  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: ssd
        resources:
          requests:
            storage: 100Gi
```

### 5. 索引器的 K8s CronJob

```yaml
# k8s/cronjob.yaml — 定期任务：重新索引/数据清理
apiVersion: batch/v1
kind: CronJob
metadata:
  name: reindexer
spec:
  schedule: "0 2 * * *"  # 每天凌晨 2 点
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: reindexer
              image: myregistry/web3-indexer:latest
              command: ["node", "dist/scripts/reindex.js"]
              env:
                - name: DATABASE_URL
                  valueFrom:
                    secretKeyRef:
                      name: web3-secrets
                      key: database-url
          restartPolicy: OnFailure
```

## 核心原理

### Docker 容器化 vs 传统部署

Docker 解决的核心问题是**环境一致性**：从开发到生产的操作系统、依赖版本、文件路径完全一致。

**Web3 场景的特殊需求**：

1. **区块链节点容器化**：Geth/Anvil/Reth 等节点打包为 Docker 镜像，确保 EVM 版本一致
2. **索引器容器化**：The Graph Node / 自定义索引器需要确定的 Postgres + IPFS 环境
3. **不可变基础设施**：Docker image 的 SHA256 digest 提供内容寻址——与 IPFS CID 理念一致

```mermaid
graph TD
    subgraph "开发环境"
        DEV["Docker Compose<br/>anvil + postgres + graph-node"]
    end
    
    subgraph "CI/CD"
        CICD["GitHub Actions<br/>docker build + push"]
    end
    
    subgraph "生产环境 (K8s)"
        K8S["Kubernetes Cluster"]
        POD1["Pod: indexer-v1.2.3"]
        POD2["Pod: anvil-fork"]
        POD3["Pod: postgres-15"]
        K8S --> POD1
        K8S --> POD2
        K8S --> POD3
    end

    DEV -->|"docker-compose up"| CICD
    CICD -->|"kubectl apply"| K8S

    style DEV fill:#60a5fa,color:#000
    style K8S fill:#4ade80,color:#000
```

### K8s 对区块链节点的适用性

**适合 K8s 的**：索引器、API 服务、无状态前端
**不适合 K8s 的**：全节点（需要持久本地存储 + 高磁盘 IO，更适合裸机/专用 VM）

原因：全节点的 LevelDB/RocksDB 对磁盘延迟极度敏感，K8s 的 CSI 存储抽象引入额外延迟，且 Pod 漂移后需要重新同步（可能数天）。

## 面试核心

### Q1: 区块链节点适合 K8s 管理吗？
**不太适合**，节点通常部署在裸金属或专用 VM 上：
- 节点需要**大容量、高速 SSD**（TB 级），K8s 的存储抽象太重
- 重启代价大（需要重新同步或从快照恢复）
- 对等网络需要**稳定的公网 IP**，K8s 的 IP 可能变化
- **例外**：轻节点、RPC 代理、索引器非常适合 K8s

### Q2: 为什么索引器数据库用 StatefulSet 而非 Deployment？
StatefulSet 提供：
1. **稳定的网络标识**：pod 名固定（`postgres-0`），方便其他服务连接
2. **持久存储绑定**：PVC 随 pod 重建而保持绑定
3. **有序扩缩容**：先创建/先删除，数据库需要有序操作

### Q3: 多阶段构建的好处？
1. **镜像尺寸小**：最终镜像只包含运行时依赖，不含编译工具
2. **安全性高**：减少攻击面（没有 devDependencies、没有源代码）
3. **层缓存**：利用 Docker 层缓存加速重复构建

### Q4: 如何在 K8s 中安全传递私钥/RPC URL？
- **K8s Secrets**：通过 `kubectl create secret` 创建
- **Sealed Secrets**：加密后可安全存储在 Git 中
- **External Secrets Operator**：从 AWS Secrets Manager / HashiCorp Vault 同步
- **绝不**放在 ConfigMap 中（ConfigMap 是明文）
- **绝不**硬编码在镜像中

## 参考资料

- [Docker 官方文档](https://docs.docker.com/) — 容器化平台完整指南
- [Kubernetes 官方文档](https://kubernetes.io/docs/) — 容器编排平台文档
- [Helm Charts](https://helm.sh/docs/) — Kubernetes 包管理工具
- [Docker Compose 文档](https://docs.docker.com/compose/) — 多容器应用编排
- [K8s 最佳实践](https://kubernetes.io/docs/concepts/configuration/overview/) — Kubernetes 配置和部署最佳实践
- [Tilt: K8s 开发工具](https://docs.tilt.dev/) — Kubernetes 本地开发体验优化
