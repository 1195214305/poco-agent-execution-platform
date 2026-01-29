# 中国大陆部署指南

本文档针对中国大陆用户在部署 Poco Agent 时可能遇到的网络和配置问题，提供完整的解决方案。

## 目录

- [前置条件](#前置条件)
- [常见问题与解决方案](#常见问题与解决方案)
- [API 中转站配置](#api-中转站配置)
- [云服务器推荐](#云服务器推荐)
- [完整部署步骤](#完整部署步骤)
- [故障排除](#故障排除)

---

## 前置条件

### 硬件要求

| 配置 | 最低要求 | 推荐配置 |
|------|----------|----------|
| CPU | 2 核 | 4 核 |
| 内存 | 4 GB | 8 GB |
| 硬盘 | 40 GB SSD | 80 GB SSD |
| 带宽 | 3 Mbps | 5 Mbps |

> **提示**：2 核 4G 可以运行，建议将 `MAX_CONCURRENT_TASKS` 设为 1-2。

### 软件要求

- Docker 20.10+
- Docker Compose v2
- Git（可选，用于克隆仓库）

---

## 常见问题与解决方案

### 问题 1：Docker 镜像拉取失败

**现象**：
```
Error response from daemon: Get "https://registry-1.docker.io/v2/": net/http: request canceled
```

**原因**：国内访问 Docker Hub 受限

**解决方案**：项目已默认使用 `ghcr.io`（GitHub Container Registry）镜像，通常可正常访问。如遇问题：

1. 配置 Docker 镜像加速器：

```bash
# 编辑 /etc/docker/daemon.json
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": [
    "https://mirror.ccs.tencentyun.com",
    "https://registry.docker-cn.com"
  ]
}
EOF
sudo systemctl restart docker
```

2. 或手动拉取镜像后启动：

```bash
# 拉取所有镜像
docker pull ghcr.io/poco-ai/poco-backend:latest
docker pull ghcr.io/poco-ai/poco-executor-manager:latest
docker pull ghcr.io/poco-ai/poco-executor:latest
docker pull ghcr.io/poco-ai/poco-frontend:latest
docker pull postgres:16-alpine
docker pull rustfs/rustfs:latest

# 然后启动服务
docker compose up -d
```

### 问题 2：executor 容器创建失败

**现象**：
```
PermissionError: [Errno 13] Permission denied: '/tmp_workspace/active'
```

**原因**：工作空间目录权限问题

**解决方案**：

```bash
# 创建目录并设置权限
mkdir -p tmp_workspace/active tmp_workspace/archive tmp_workspace/temp
chmod -R 777 tmp_workspace

# 在 .env 中确保使用 root 用户（默认已配置）
# EXECUTOR_UID=0
# EXECUTOR_GID=0
```

### 问题 3：RustFS 权限错误

**现象**：
```
Io error: Permission denied (os error 13)
```

**原因**：RustFS 数据目录权限不正确

**解决方案**：

```bash
mkdir -p oss_data
sudo chown -R 10001:10001 oss_data
# 或使用更宽松的权限
chmod -R 777 oss_data
```

### 问题 4：Claude API 连接失败

**现象**：AI 对话无响应，日志显示 API 连接超时

**原因**：国内无法直接访问 `api.anthropic.com`

**解决方案**：使用 API 中转站服务（见下一节）

---

## API 中转站配置

由于 Claude API 官方地址在国内无法直接访问，需要使用中转站服务。

### 推荐中转站

| 中转站 | 网址 | 特点 | 支付方式 |
|--------|------|------|----------|
| AnyRouter | https://anyrouter.top | 新用户有免费额度 | 支付宝 |
| ClaudeHub | https://api.qinzhiai.com | 700+ 模型支持 | 支付宝/微信 |
| 简易API | https://jeniya.top | 稳定按量付费 | 支付宝/微信 |

### 配置步骤

1. 注册中转站账号并获取 API Key

2. 编辑 `.env` 文件：

```bash
# Claude API 配置
ANTHROPIC_AUTH_TOKEN=你的中转站API密钥
ANTHROPIC_BASE_URL=https://api.anyrouter.top

# 默认模型（根据中转站支持的模型选择）
DEFAULT_MODEL=claude-sonnet-4-20250514
```

3. 重启服务：

```bash
docker compose down
docker compose up -d
```

### 验证 API 配置

```bash
# 查看 executor-manager 日志
docker compose logs executor-manager --tail 50

# 正常应该看到：
# RunPullService started (worker_id=xxx, lease=180s, max_concurrent=5)
```

---

## 云服务器推荐

### 阿里云

| 套餐 | 配置 | 价格 | 适合场景 |
|------|------|------|----------|
| 学生机 | 2核2G | 99元/年 | 测试体验 |
| e 实例 | 2核4G | ~150元/年 | 基础使用 |
| u1 实例 | 4核8G | ~400元/年 | 生产环境 |

**免费试用**：https://free.aliyun.com/

### 腾讯云

| 套餐 | 配置 | 价格 | 适合场景 |
|------|------|------|----------|
| 轻量应用服务器 | 2核2G | 45元/年起 | 测试体验 |
| 标准型 S5 | 2核4G | ~200元/年 | 基础使用 |

**新用户优惠**：https://cloud.tencent.com/act/new

### 配置建议

- **2 核 2G**：将 `MAX_CONCURRENT_TASKS` 设为 1，并添加 2G swap
- **2 核 4G**：将 `MAX_CONCURRENT_TASKS` 设为 1-2
- **4 核 8G**：可使用默认配置

---

## 完整部署步骤

### 步骤 1：准备服务器

```bash
# SSH 连接服务器
ssh root@你的服务器IP
```

### 步骤 2：安装 Docker

```bash
# 安装 Docker
curl -fsSL https://get.docker.com | sh
systemctl enable docker && systemctl start docker

# 安装 Docker Compose
curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# 验证安装
docker --version
docker-compose --version
```

### 步骤 3：添加 Swap（2 核 4G 及以下建议）

```bash
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab

# 验证
free -h
```

### 步骤 4：获取项目代码

```bash
cd /root

# 方式一：Git 克隆（如果能访问 GitHub）
git clone https://github.com/你的用户名/poco-agent.git
cd poco-agent

# 方式二：下载 ZIP 并解压
# 先在本地下载 ZIP，然后通过 SFTP 上传到服务器
unzip poco-agent-main.zip
cd poco-agent-main
```

### 步骤 5：配置环境变量

```bash
cp .env.example .env

# 编辑配置
vi .env
# 或使用 sed 命令
sed -i 's|ANTHROPIC_AUTH_TOKEN=.*|ANTHROPIC_AUTH_TOKEN=你的API密钥|' .env
sed -i 's|ANTHROPIC_BASE_URL=.*|ANTHROPIC_BASE_URL=https://api.anyrouter.top|' .env
```

**必须配置的项目**：

```bash
# Claude API 密钥（必须）
ANTHROPIC_AUTH_TOKEN=你的中转站API密钥

# 中转站地址（必须）
ANTHROPIC_BASE_URL=https://api.anyrouter.top

# 安全密钥（生产环境必须修改）
BACKEND_SECRET_KEY=你的随机密钥
INTERNAL_API_TOKEN=你的内部令牌
CALLBACK_TOKEN=你的回调令牌

# 资源限制（根据服务器配置）
MAX_CONCURRENT_TASKS=2
```

### 步骤 6：准备目录和权限

```bash
# 创建工作目录
mkdir -p tmp_workspace/active tmp_workspace/archive tmp_workspace/temp
mkdir -p oss_data

# 设置权限
chmod -R 777 tmp_workspace
sudo chown -R 10001:10001 oss_data
```

### 步骤 7：配置防火墙

在云服务器控制台的安全组/防火墙中开放以下端口：

| 端口 | 用途 |
|------|------|
| 3000 | 前端网页 |
| 8000 | 后端 API |
| 8001 | 执行器管理器 |
| 9000 | S3 存储（可选） |

### 步骤 8：启动服务

```bash
# 拉取镜像（首次需要等待较长时间）
docker compose pull

# 启动服务
docker compose up -d

# 查看状态
docker compose ps

# 查看日志
docker compose logs -f
```

### 步骤 9：访问系统

打开浏览器访问：

- 前端：`http://你的服务器IP:3000`
- 后端 API：`http://你的服务器IP:8000/docs`

---

## 故障排除

### 查看服务状态

```bash
docker compose ps
```

所有服务应显示 `running` 状态。

### 查看日志

```bash
# 查看所有服务日志
docker compose logs -f

# 查看特定服务
docker compose logs backend --tail 100
docker compose logs executor-manager --tail 100
docker compose logs frontend --tail 100
```

### 重启服务

```bash
docker compose down
docker compose up -d
```

### 完全清理重装

```bash
# 停止并删除所有容器和数据卷
docker compose down -v

# 删除数据目录
rm -rf tmp_workspace oss_data

# 重新开始
mkdir -p tmp_workspace oss_data
chmod -R 777 tmp_workspace
sudo chown -R 10001:10001 oss_data
docker compose up -d
```

### 常见错误代码

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| `Permission denied` | 目录权限问题 | 检查 tmp_workspace 和 oss_data 权限 |
| `Connection refused` | 服务未启动 | 检查 docker compose ps |
| `All connection attempts failed` | executor-manager 无法连接 backend | 检查网络和配置 |
| `API key invalid` | 中转站密钥错误 | 检查 ANTHROPIC_AUTH_TOKEN |

---

## 更多帮助

- 项目文档：`docs/zh/README.md`
- 配置说明：`docs/zh/configuration.md`
- Docker Compose：`docs/zh/docker-compose.md`

如有问题，欢迎加入微信群交流。
