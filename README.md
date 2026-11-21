# 任务交接与证据回读 · ContextRail Evidence Handoff

从已配置的 ContextRail MCP 找到任务交接与最新纠正，按原始引用回读取证。

市场版本提供配置和启动入口，运行权限通过独立组件或 MCP 单独授权。

## 配置 MCP

在 AGH「连接（MCP）」建立 ID 为 `contextrail` 的 stdio 连接。命令为 Python（安装了 ContextRail 可选 `mcp` 依赖），参数依次是 `-m`、`contextrail`、`mcp`、`--workspace`、实际工作区绝对路径、`--session`、现有 ContextRail 会话 ID。运行文件和数据目录需满足 AGH 宿主策略。核对配置后测试并启用连接。

此连接绑定工作区和会话。优先调用 `context.search`，按返回的引用调用 `context.get`，有 snapshot 时可调用 `context.list`。 [原项目接入说明](https://github.com/wblxr408/ContextRail/blob/main/SELF_USE.md)

从「智能体」启动「任务交接与证据回读」，在草稿中填写实际问题。 [AGH MCP 配置](https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/mcp.zh-CN.md)
