# 基础设施即代码 (Terraform/Pulumi)

## 技术背景

传统运维通过 Web 控制台或 CLI 手动创建资源（EC2 实例、RDS 数据库、负载均衡器）。但 Web3 项目需要管理的基础设施特别复杂：多个 RPC 节点、跨区域索引器、监控告警、安全组规则。手动管理意味着：

- 每次创建环境都要重新点击
- 无法追踪谁改了什么
- 灾备恢复无法自动化
- 审计合规困难

**Infrastructure as Code（IaC）** 用代码定义基础设施，版本化管理，可复现、可审计、可自动化。Terraform（HashiCorp）是 IaC 的事实标准；Pulumi 用通用编程语言（TS/Python/Go）定义基础设施，对全栈开发者更友好。

## 解决的痛点

| 痛点 | IaC 方案 |
|------|---------|
| 手动创建易出错 | 声明式配置，自动创建 |
| 环境不一致 | 同一份代码创建 staging/prod |
| 变更无记录 | Git 历史 = 审计日志 |
| 灾备困难 | 一条命令重建全部基础设施 |
| 成本优化 | 减少闲置资源 |

## 模块与 Demo

### 1. Terraform 基础配置

```json
# main.tf — Web3 后端基础设施
terraform {
  required_version = ">= 1.5"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  backend "s3" {
    bucket = "my-web3-tfstate"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}

provider "aws" {
  region = var.aws_region
}

# 变量
variable "aws_region" {
  default = "us-east-1"
}

variable "environment" {
  default = "production"
}
```

### 2. 索引器基础设施

```json
# indexer.tf

# VPC 网络
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = {
    Name = "web3-${var.environment}"
  }
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  availability_zone = "us-east-1a"

  tags = {
    Name = "web3-private-${var.environment}"
  }
}

# 安全组
resource "aws_security_group" "indexer" {
  name        = "web3-indexer-${var.environment}"
  description = "Indexer security group"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "API"
    from_port   = 3000
    to_port     = 3000
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# RDS PostgreSQL（索引器数据库）
resource "aws_db_instance" "indexer_db" {
  identifier     = "web3-indexer-${var.environment}"
  engine         = "postgres"
  engine_version = "16"
  instance_class = "db.r6g.xlarge"

  allocated_storage     = 500  # 链上数据需要大存储
  storage_type          = "gp3"
  storage_encrypted     = true

  db_name  = "indexer"
  username = var.db_username
  password = random_password.db_password.result

  vpc_security_group_ids = [aws_security_group.indexer.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name

  backup_retention_period = 30
  backup_window           = "03:00-04:00"
  maintenance_window      = "sun:04:00-sun:05:00"

  skip_final_snapshot = false
  final_snapshot_identifier = "web3-indexer-final-${var.environment}"

  tags = {
    Environment = var.environment
    Project     = "web3-indexer"
  }
}

# 给数据库生成随机密码
resource "random_password" "db_password" {
  length  = 32
  special = false
}

# ECS 集群（运行索引器容器）
resource "aws_ecs_cluster" "indexer" {
  name = "web3-indexer-${var.environment}"
}

resource "aws_ecs_task_definition" "indexer" {
  family                   = "web3-indexer"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "1024"
  memory                   = "2048"
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn

  container_definitions = jsonencode([
    {
      name  = "indexer"
      image = "myregistry/web3-indexer:latest"
      portMappings = [
        {
          containerPort = 3000
          protocol      = "tcp"
        }
      ]
      environment = [
        {
          name  = "DATABASE_URL"
          value = "postgresql://${var.db_username}:${random_password.db_password.result}@${aws_db_instance.indexer_db.endpoint}/indexer"
        },
        {
          name  = "RPC_URL"
          value = var.rpc_url
        }
      ]
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          awslogs-group         = "/ecs/web3-indexer"
          awslogs-region        = var.aws_region
          awslogs-stream-prefix = "ecs"
        }
      }
    }
  ])
}

resource "aws_ecs_service" "indexer" {
  name            = "web3-indexer"
  cluster         = aws_ecs_cluster.indexer.id
  task_definition = aws_ecs_task_definition.indexer.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = [aws_subnet.private.id]
    security_groups  = [aws_security_group.indexer.id]
    assign_public_ip = false
  }
}
```

### 3. Pulumi 替代方案（TypeScript）

```typescript
// index.ts — 与 Terraform 等效的 Pulumi 配置
import * as pulumi from "@pulumi/pulumi"
import * as aws from "@pulumi/aws"
import * as random from "@pulumi/random"
import * as awsx from "@pulumi/awsx"

const config = new pulumi.Config()
const environment = config.get("environment") || "production"

// VPC
const vpc = new awsx.ec2.Vpc(`web3-${environment}`, {
  cidrBlock: "10.0.0.0/16",
  numberOfAvailabilityZones: 2,
})

// RDS
const dbPassword = new random.RandomPassword("db-password", {
  length: 32,
  special: false,
})

const db = new aws.rds.Instance("indexer-db", {
  engine: "postgres",
  engineVersion: "16",
  instanceClass: "db.r6g.xlarge",
  allocatedStorage: 500,
  dbName: "indexer",
  username: "postgres",
  password: dbPassword.result,
  vpcSecurityGroupIds: [vpc.defaultSecurityGroupId],
  backupRetentionPeriod: 30,
  storageEncrypted: true,
})

// ECS Fargate
const cluster = new aws.ecs.Cluster("indexer-cluster")

const taskDefinition = new aws.ecs.TaskDefinition("indexer-task", {
  family: "web3-indexer",
  cpu: "1024",
  memory: "2048",
  networkMode: "awsvpc",
  requiresCompatibilities: ["FARGATE"],
  executionRoleArn: /* IAM role ARN */,
  containerDefinitions: JSON.stringify([
    {
      name: "indexer",
      image: "myregistry/web3-indexer:latest",
      portMappings: [{ containerPort: 3000 }],
      environment: [
        { name: "DATABASE_URL", value: pulumi.interpolate`postgresql://postgres:${dbPassword.result}@${db.endpoint}/indexer` },
      ],
    },
  ]),
})

const service = new aws.ecs.Service("indexer-svc", {
  cluster: cluster.arn,
  taskDefinition: taskDefinition.arn,
  desiredCount: 2,
  launchType: "FARGATE",
  networkConfiguration: {
    subnets: vpc.privateSubnetIds,
    securityGroups: [vpc.defaultSecurityGroupId],
    assignPublicIp: false,
  },
})

// 导出
export const dbEndpoint = db.endpoint
export const clusterName = cluster.name
```

### 4. 环境管理

```json
# terraform/workspaces — 多环境管理
# 使用 Terraform Workspaces
terraform workspace new staging
terraform workspace new production

# 切换环境
terraform workspace select staging
terraform apply -var-file="staging.tfvars"

terraform workspace select production
terraform apply -var-file="production.tfvars"
```

```json
# staging.tfvars
environment   = "staging"
db_instance   = "db.t3.medium"
indexer_count = 1
rpc_url       = "https://sepolia.infura.io/v3/xxx"

# production.tfvars
environment   = "production"
db_instance   = "db.r6g.xlarge"
indexer_count = 3
rpc_url       = "https://mainnet.infura.io/v3/xxx"
```

### 5. 状态管理和 CI

```yaml
# .github/workflows/terraform.yml
name: Terraform

on:
  pull_request:
    paths:
      - 'terraform/**'

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.7"

      - name: Terraform fmt
        run: terraform fmt -check -recursive

      - name: Terraform plan
        run: |
          cd terraform
          terraform init
          terraform workspace select staging
          terraform plan -var-file="staging.tfvars"
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

## 核心原理

### IaC 的声明式哲学

IaC（Infrastructure as Code）的核心原则：**用声明式配置描述期望状态，由工具保证实际状态趋同**。

Terraform 的工作流程：

```mermaid
sequenceDiagram
    participant DEV as 开发者
    participant TF as Terraform CLI
    participant STATE as State (S3/Remote)
    participant CLOUD as Cloud API (AWS/Azure/GCP)

    DEV->>TF: 编写 .tf 文件
    DEV->>TF: terraform plan
    TF->>STATE: 读取当前状态
    STATE-->>TF: current state
    TF->>TF: 计算 diff (desired - current)
    TF-->>DEV: 📋 Plan: 3 to add, 1 to change, 0 to destroy

    DEV->>TF: terraform apply
    TF->>CLOUD: Create VM / RDS / VPC...
    CLOUD-->>TF: ✅ Created
    TF->>STATE: 更新状态文件
    STATE-->>TF: ✅ State locked & updated
    TF-->>DEV: ✅ Apply complete
```

### 为什么 Terraform State 不能放本地？

三个核心原因：
1. **团队协作**：多人操作同一套基础设施，需要共享状态
2. **状态锁定**：S3 + DynamoDB 提供分布式锁，防止并发 apply
3. **审计**：State 是基础设施的"真相源"，需要版本化存储

对 Web3 而言，IaC 特别适合管理 RPC 节点集群、索引器集群、负载均衡器等可重复部署的基础设施。

## 面试核心

### Q1: Terraform State 为什么不能放在本地？
1. **团队协作**：多个工程师需要访问同一份状态
2. **CI/CD**：CI runner 每次是新环境，没有本地状态
3. **安全性**：Terraform state 包含敏感信息（数据库密码等），S3 + KMS 加密
4. **锁定**：Remote backend 提供状态锁（DynamoDB），防止并发修改冲突

### Q2: Terraform 和 Pulumi 如何选择？
| 维度 | Terraform | Pulumi |
|------|-----------|--------|
| 语言 | HCL（专用 DSL） | TS/Python/Go/C# |
| 学习成本 | 低（声明式） | 低（通用语言） |
| 抽象能力 | 模块/HCL | 函数/类/循环 |
| 社区/Provider | 最成熟 | 快速增长 |
| 推荐 | 运维团队 | 全栈开发团队 |

Web3 团队通常全栈背景，Pulumi 能复用 TypeScript 技能更好。但 Terraform 的生态（Provider、Module）更成熟。

### Q3: 如何处理 Terraform 的敏感数据（私钥、RPC URL）？
1. **Terraform Variables + CLI**：`terraform apply -var="rpc_key=..."`（敏感变量不存文件）
2. **HashiCorp Vault**：集中式 Secret 管理
3. **AWS Secrets Manager**：`data "aws_secretsmanager_secret_version"`
4. **标记为 sensitive**：`sensitive = true` 防止在输出中打印

### Q4: ECS Fargate vs EKS for Web3 索引器？
- **ECS Fargate**：简单、无服务器、无需管理 K8s 集群。适合中小规模索引器。
- **EKS**：适合复杂微服务架构、需要精细网络控制、已有 K8s 经验。
- Web3 索引器通常选 ECS Fargate（足够用且运维简单）。

## 参考资料

- [Terraform 官方文档](https://developer.hashicorp.com/terraform/docs) — 基础设施即代码核心工具
- [Pulumi 文档](https://www.pulumi.com/docs/) — 现代 IaC 平台，支持多种语言
- [AWS CDK 文档](https://docs.aws.amazon.com/cdk/) — AWS Cloud Development Kit
- [Ansible 文档](https://docs.ansible.com/) — 配置管理和自动化部署
- [OpenTofu](https://opentofu.org/docs/) — Terraform 的开源替代方案
- [Terragrunt](https://terragrunt.gruntwork.io/docs/) — Terraform 封装工具，简化多环境管理
