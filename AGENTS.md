# AGENTS.md（dsh-deploy）

只记猜不到的规则；通用工程约定见 `dsh-design` 规则母本。

- `deploy/releases/latest.yaml` 内容冻结：只在发布节奏需要时更新组件 tag / digest，不得改动字段结构、注释口径或 registry 口径；改动前先报用户批准。
- 拉镜像前先查磁盘余量（`df -h`），根盘紧张时先清理再拉取，不许在没看磁盘的情况下批量拉镜像。
- PR 阶段不构建镜像；测试镜像只推 `-test` 仓库名，批次头手动触发构建。
- 本仓不放源码与 Dockerfile；构建上下文归 `dsh-platform` 对应 tag。
- 未核实的事项写"未核实"，不推断补齐。
