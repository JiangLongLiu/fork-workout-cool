# Workout Cool - Windows Docker 部署文档

> 本文档目录提供了在 Windows 11 环境下使用 Docker 从源码构建和部署 Workout Cool 应用的完整指南。

## 📋 文档概览

本目录包含以下文档，涵盖构建、部署、运维和故障排除的完整流程：

### 核心文档

1. **[01-构建指南.md](01-构建指南.md)** - 构建指南
   - Docker 镜像构建流程
   - 代理配置详解
   - Dockerfile.windows 说明
   - 构建参数和选项

2. **[02-部署指南.md](02-部署指南.md)** - 部署指南
   - docker-compose.yml 配置说明
   - 环境变量配置详解
   - 容器编排和网络配置
   - 初始化和验证步骤

3. **[03-运维指南.md](03-运维指南.md)** - 运维指南
   - 日常运维命令
   - 日志查看和监控
   - 数据备份和恢复
   - 应用更新流程

4. **[04-故障排除.md](04-故障排除.md)** - 故障排除文档
   - 常见问题及解决方案
   - 错误诊断方法
   - 调试技巧
   - Windows 特定问题

5. **[05-用户手册.md](05-用户手册.md)** - 最终用户手册
   - 完整的端到端部署流程
   - 环境准备清单
   - 快速启动指南
   - 常用命令速查表

## 🚀 快速启动

如果您已经完成了环境准备，可以使用以下命令快速启动应用：

```powershell
# 1. 切换到 docker-compose 目录
cd e:\Qoder_workspace\fork-workout-cool\docs\docker-windows-build

# 2. 构建镜像（首次部署或代码更新后）
docker compose build --no-cache

# 3. 启动所有服务
docker compose up -d

# 4. 查看服务状态
docker compose ps

# 5. 查看应用日志
docker compose logs -f workout_cool

# 6. 访问应用
# 在浏览器中打开 http://localhost:3000
```

## 📁 关键文件位置

### 项目源码
- **项目根目录**: `e:\Qoder_workspace\fork-workout-cool\`
- **Docker 配置**: `e:\Qoder_workspace\fork-workout-cool\Dockerfile.windows`
- **编排配置**: `e:\Qoder_workspace\fork-workout-cool\docs\docker-windows-build\docker-compose.yml`

### 容器工作目录
- **工作根目录**: `E:\dockers\fork-workout-cool\`
- **数据库数据**: `E:\dockers\fork-workout-cool\pgdata\`
- **环境配置**: `E:\dockers\fork-workout-cool\.env`

## 🛠️ 技术栈

- **基础镜像**: node:20-alpine
- **数据库**: PostgreSQL 15
- **应用框架**: Next.js 15.2.6
- **ORM**: Prisma
- **包管理器**: pnpm
- **容器编排**: Docker Compose

## 🔧 核心特性

### 代理配置
- 构建阶段使用 `host.docker.internal:7890` 代理
- 仅用于下载 npm 依赖
- 运行时不使用代理

### 多阶段构建
1. **base**: 安装 Node.js 和 pnpm
2. **deps**: 下载和安装依赖（使用代理）
3. **builder**: 构建 Next.js 应用
4. **runner**: 生产运行环境

### 数据持久化
- PostgreSQL 数据持久化到本地目录
- 容器重启后数据不丢失
- 支持数据备份和恢复

### 健康检查
- PostgreSQL: 5 秒间隔健康检查
- 应用服务: 30 秒间隔健康检查
- 自动重启机制

## 📊 系统架构

```
┌─────────────────────────────────────────────┐
│  Windows 11 Host                            │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  Docker Desktop                       │ │
│  │                                       │ │
│  │  ┌─────────────────────────────────┐ │ │
│  │  │  workout-network (bridge)       │ │ │
│  │  │                                 │ │ │
│  │  │  ┌──────────────┐  ┌──────────┐│ │ │
│  │  │  │  PostgreSQL  │  │ Next.js  ││ │ │
│  │  │  │  Container   │  │ Container││ │ │
│  │  │  │  Port: 5432  │  │Port: 3000││ │ │
│  │  │  └──────┬───────┘  └─────┬────┘│ │ │
│  │  │         │                 │     │ │ │
│  │  └─────────┼─────────────────┼─────┘ │ │
│  │            │                 │       │ │
│  └────────────┼─────────────────┼───────┘ │
│               │                 │         │
│  ┌────────────▼─────────────────▼───────┐ │
│  │  Volume Mounts                       │ │
│  │  E:\dockers\fork-workout-cool\       │ │
│  │    ├── pgdata\        (PostgreSQL)   │ │
│  │    └── .env           (Config)       │ │
│  └──────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

## 🎯 部署模式

本配置采用**基础功能模式**：
- ✅ 用户认证和注册
- ✅ 训练计划管理
- ✅ 训练会话记录
- ✅ 统计分析功能
- ❌ Google OAuth（已禁用）
- ❌ 邮件服务（已禁用）
- ❌ Stripe 支付（已禁用）

## 📞 获取帮助

遇到问题时，请按以下顺序查阅文档：

1. 查看 [04-故障排除.md](04-故障排除.md) 中是否有类似问题
2. 检查容器日志：`docker compose logs workout_cool`
3. 验证环境配置：`cat E:\dockers\fork-workout-cool\.env`
4. 检查容器状态：`docker compose ps`
5. 查看详细日志：`docker compose logs -f`

## 🔄 更新记录

### 2026-01-29 初始版本
- ✅ 创建 Dockerfile.windows 支持 Windows 构建
- ✅ 配置代理用于依赖下载
- ✅ 实现多阶段构建优化镜像大小
- ✅ 集成 PostgreSQL 数据库
- ✅ 配置数据持久化
- ✅ 添加健康检查机制
- ✅ 完成文档编写

## 📝 注意事项

1. **代理要求**: 构建前确保 `http://127.0.0.1:7890` 代理服务可用
2. **端口占用**: 确保端口 3000 和 5432 未被占用
3. **磁盘空间**: 至少预留 5GB 空间用于镜像和数据
4. **Docker 版本**: 需要 Docker Desktop for Windows 最新版本
5. **Git 分支**: 本配置位于 `docker-windows-build` 分支

## 📚 相关链接

- [Dockerfile.windows](../../Dockerfile.windows) - Windows Docker 构建配置
- [docker-compose.yml](docker-compose.yml) - 容器编排配置
- [.env.template](.env.template) - 环境变量模板

---

**维护者**: AI Assistant  
**创建日期**: 2026-01-29  
**最后更新**: 2026-01-29
