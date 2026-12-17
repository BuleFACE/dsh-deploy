# dsh-deploy · DSH 平台部署清单仓

DSH 平台栈的跨组件部署件：整栈 compose、平台侧 k8s 清单、依赖件、发布清单、VM 同步脚本与镜像版本表。

- 来源：从 `dsh-platform@795c0dd`（2026-12-13 main）经 `git subtree split --prefix=deploy` 迁出，历史保留。
- 本仓只放声明式部署件与编排；**镜像构建不在本仓**，Dockerfile 与镜像构建流水线归 `dsh-platform`。

## 目录布局

保留 `deploy/` 前缀（与 `dsh-platform` 迁出前的路径一致）：仓内脚本的 `$(dirname $0)/..`、`../..` 同级跳转以及既有 `deploy/<件>/` 路径引用均按原布局成立。

| 目录 | 内容 |
|---|---|
| `deploy/compose/` | 单机最小集编排（platform-core / engine-bridge / dsh-runtime / mongo / nats / postgres）、bootstrap 种子、initdb SQL、MCP 演示占位服务 |
| `deploy/deps/` | 依赖件 k8s 清单：PostgreSQL、MinIO、MongoDB、Namespace |
| `deploy/gitea/` | 测试机 Gitea（配置仓 / 项目仓后端）compose |
| `deploy/k8s/` | 平台侧 k8s / k3s 清单与渲染脚本（dsh23、b31、b34、23-available-set、24-engine-real、27-rbac） |
| `deploy/portal/` | 存量会话门户（LibreChat 二开）ConfigMap / Secret / Deployment 清单 |
| `deploy/releases/` | 发布清单：`latest.yaml`（同步器唯一真源）与历史批次清单 |
| `deploy/vm/` | VM 自动同步器、回滚 / 更新脚本、systemd 单元、健康与状态库、用例脚本 |
| `deploy/pipeline/` | 手工交付三步 runbook 与 Gitee Go 构建流水线草案 |

## 与 dsh-platform 的边界

- **发布清单唯一真源**：`deploy/releases/latest.yaml` 只在本仓维护，**内容冻结**——除按发布节奏更新组件 tag / digest 外不得改动；`dsh-platform` 侧不再保留该文件副本。
- **镜像构建上下文在 dsh-platform**：compose 与 k8s 清单中出现的 `packages/...` 源码挂载、`deploy/docker/*.Dockerfile`、`deploy/engine/` 引擎构建件均属 `dsh-platform` 对应 tag；本仓不含源码与 Dockerfile。构建上下文按 `dsh-platform` 当次 tag 取用，不要在本仓内复制源码路径。
- 清单内不写凭据、不写环境地址；镜像 tag 禁止 `latest`，占位值由 Secret / overlay / 环境注入。

## 镜像版本表

以 `deploy/releases/latest.yaml` 为准（registry.host / namespace / components.<comp>.tag / digest）。历史批次见同目录 `batch-26.yaml`。

## 验收口径

- `deploy/releases/latest.yaml` 与迁出前 `dsh-platform@795c0dd` 字节一致（sha256 见 S2-S4 报告）。
- VM 脚本相对路径：`deploy/vm/tests/` 用例经 `$HERE/../state.lib.sh`、`$HERE/../health.lib.sh`、`$HERE/../dsh-sync.sh` 引同级脚本，布局未变。
