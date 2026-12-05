---
title: 英语单词本地运行与部署目录说明
summary: 区分根 Compose、各项目 Compose、集中 deploy 目录和辅助重启脚本的适用范围。
---

# 英语单词本地运行与部署目录说明

> 2026-11-14：数据库切换已由用户授权，Mini 数据为准。当前各后端统一使用 `100.120.144.76:5432/study_workbench.public`；下文旧库名仅表示历史业务分组，不再是物理数据库连接。当前规则见工作空间根 `AGENTS.md` 和 `docs/MINI_DATABASE_CONSOLIDATION_20261114.md`。


## 运行入口

- Docker 全量启动的唯一配置入口是仓库根 `.env.local`，唯一正式命令是根 `deploy-compose-full.sh`。
- 新电脑首次运行时复制根 `.env.example` 为 `.env.local`，填写该电脑实际可访问的 PostgreSQL、Redis、MinIO 和可选 CLI 路径。不要在六个子项目中分别维护连接配置。
- 根 `docker-compose.yml` 主要组合 Vue 用户前端、Java 后端、PostgreSQL 和 Redis。
- 各子项目自己的 `docker-compose.yml` 用于该项目独立运行或联调。
- `deploy/frontend/` 与 `deploy/backend/` 保存六个 Project 的集中部署配置，区分快速或完整更新模式。
- 根目录 `restart_all_services.sh`、`restart_service_common.sh` 及各项目重启脚本是运维辅助入口。
- `scripts/` 保存一次性或批处理工具，运行前必须先阅读脚本参数和数据影响。

## Context Router 运行编排

- Context Router 作为控制面保存 Workspace `start` 包装器、Workspace 级路径、六个 Project 的执行顺序，以及各 Project 的 `fast/full` 部署快照；它不保存本机连接值。
- Context Router Host Runtime Runner 由用户在 Context Router 仓库手动启动，不使用 Docker/launchd 开机自启动。它只领取服务端已物化的不可变快照，验证 manifest 后执行固定 `deploy.sh`。
- 本 Workspace 的 `start/deploy.sh` 只允许调用 `"$WORKSPACE_HOST_ROOT/deploy-compose-full.sh"`。根全量脚本负责读取 `.env.local`、校验当前电脑差异并启动全部六个项目。
- Codex 在本 Workspace 任意子目录收到启动请求时调用 `start_workspace`；代码修改完成后调用一次 `apply_workspace_changes`。两种调用都必须用 `get_workspace_operation` 等待终态。
- Project 源码变更按最长源码前缀路由；依赖、锁文件、Dockerfile 或 Compose 变更使用 `full`，其他业务源码使用 `fast`。根部署入口、`.env.example` 和登记的公共运行脚本变化使用 Workspace `start`。
- `.env.local` 继续只存在目标仓库且被 Git 忽略；其 PostgreSQL、Redis、MinIO 与本机 CLI 路径只由目标根脚本加载，不进入 MCP 参数、Context Router 数据库、快照或日志摘要。

## Docker 全量启动

```bash
cp .env.example .env.local
$EDITOR .env.local
./deploy-compose-full.sh --check
./deploy-compose-full.sh
```

`.env.local` 是每台电脑唯一需要维护的私有运行配置，并被 Git 忽略。脚本会从自身位置解析仓库根目录，因此可以从任意当前目录调用。

配置中的 Host 表示宿主机可访问地址。值为 `127.0.0.1`、`localhost` 或 `::1` 时，脚本自动为 Docker 容器派生 `host.docker.internal`；远程 IP 和域名保持不变。用户不需要分别填写宿主机 DSN 和容器 DSN。

`word_select_dashboard/word-agent/.env` 与 `word_select_dashboard/server/config.yaml` 继续服务于历史原生启动兼容，不属于 Docker 全量启动的配置入口。全量脚本不会从它们读取机器差异。

`--check` 在构建前验证根配置、六份 Compose、外部依赖地址和可选 CLI 路径；成功后不会创建镜像或容器。正式启动还会启动宿主机 CLI Runner，并验证六个目标容器、三个后端/Agent 和三个前端。

## 推荐核对顺序

1. 明确要启动的是用户主站组合、单个 Project，还是全部六个 Project。
2. 核对镜像构建上下文、挂载文件、环境变量来源和依赖服务。
3. 启动后分别验证静态页面、REST 健康检查、WebSocket、数据库、Redis 和 Agent 外部依赖。
4. 不把“容器处于 running”当作业务可用；至少执行对应健康检查或代表性只读请求。

## 安全约束

- 文档不记录真实密码、Token、模型 Key 或对象存储密钥。
- 部署文件包含敏感值时，应通过环境变量或本机受控配置注入，并限制版本库暴露。
- 修改端口、代理或服务名后同步更新请求寻址与相关链路文档。

## 2026-12-05 · 对象存储凭据注入

受版本控制的 Word Agent Compose 与 Go `config.docker.yaml` 不再保存 MinIO 访问凭据。Word Agent Compose 必须由现有私有运行配置提供 `MINIO_ACCESS_KEY` 和 `MINIO_SECRET_KEY`，缺少时 Compose 校验失败；它们映射为容器内的 `WORD_AGENT_MINIO_ACCESS_KEY_ID` 和 `WORD_AGENT_MINIO_SECRET_ACCESS_KEY`。Go 配置中的对应值留空，由已有 Viper 环境绑定读取同名 `MINIO_ACCESS_KEY` 和 `MINIO_SECRET_KEY`，不会将 YAML 中的 `${...}` 当成环境变量展开。

本次仅整理源码配置，不修改 `.env.local`、既有登录部署派生配置或运行容器，也不轮换凭据。已进入 Git 历史的旧凭据不会因本次文件修改而从历史中消失；如需轮换，须另行协调对象存储及使用方。

## 2026-11-21 · MacBook 用户登录自启动

用户授权建立独立网关空间 `english-word-workforce`。Book 使用既有登录项 `com.conchi.english-projects.autostart`，通过原本机 Launcher 管理六项 Compose。登录后一次执行，不持续保活；先等待已有 Docker 及 Mini PostgreSQL/Redis/MinIO，再按登记依赖启动三个前端和三个后端。仅启动已有镜像，不执行正常全量部署中的构建、迁移或 CLI Runner。

私有部署派生物位于根 `.runtime-config/mgw-login.compose.json`、`mgw-login.launcher.json`、`dashboard.login.yaml`，均不提交，机器差异仍来自根 `.env.local`。Go 私有登录配置关闭自动迁移，启动不从 YAML 植入 AI 配置；Word Agent 登录镜像明确设置 `WORD_AGENT_WRONG_WORD_PROCESSOR_ENABLED=false`，不恢复或消费错词任务。全部新容器 restart=no、宿主端口绑定127.0.0.1，旧停止容器保留。正常手动全量部署入口不变；同一时刻不可混用两套实例，端口被占用应先核对归属，不结束未知进程。

入口：抢词前端6111、完形前端6014、运营前端6016；Java6012/api/health（WebSocket6013）、Go6015/health、Word Agent6017/docs。网关运行应用仅在状态上报确认运行时展示对应六卡片。后续更新配置/镜像需同步 Launcher 登记并审核登录 manifest 的完整依赖哈希。当前用户登录清单验收通过，真实整机重启和完整业务链路仍未验收。
