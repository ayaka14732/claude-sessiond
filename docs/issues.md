# 未解决的问题

本页记录有待 Claude Code CLI 或 SDK 上游改动才能解决的问题。升级 SDK 后按“确认方法”检查，解决后更新代码与文档并删去该条。

## SDK 会话不能使用智能体团队

开启 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 后，带 `name` 的 Agent 调用派生的仍是 `local_agent`，不是 teammate（替代用法见[子智能体](guide/sessions.md#子智能体)）。CLI 2.1.337 只在交互式启动时调用 `initializeSessionTeam` 建立会话的团队，而 SDK 启动的 CLI 不是交互式会话；派生 teammate 又依赖这个团队，否则报错 `session team not initialized`。`--agent-teams` 只是功能开关，会话中途也没有创建团队的工具。CLI 自带的后台会话（`claude --bg`）是交互式会话，可以使用团队，但不经守护进程托管。

上游：[anthropics/claude-code#115152](https://github.com/anthropics/claude-code/issues/115152)，请求为 SDK 会话提供显式启用团队的选项。

确认方法：在打包的 CLI 中查看 `initializeSessionTeam` 的调用条件，或实测带 `name` 的 Agent 产生的 `task_type` 是否为 `in_process_teammate`。

解决之后：恢复使用指南中的团队说明（`teammateMode` 设为 `in-process`；以环境变量开启时需要 `--keep-env`）；确认 teammate 出现在 `background_tasks_changed` 中，并处理空闲的 teammate（CLI 中仍为 `running`，只另有 `isIdle` 标记）使会话永不休眠的问题。

## 事件中的用户消息不含图片

`images` 附带的图片会写入会话记录，`/history` 中这条用户消息的 `content` 先是 `image` 块、后是 `text` 块；但同一条消息在事件中的 `UserMessage` 只有文字。SDK 0.2.190 的 `message_parser` 解析用户消息时只保留 `text`、`tool_use` 与 `tool_result` 块，其他块被丢弃。客户端要显示消息中的图片，需从 `/history` 读取。

确认方法：发送一条带图片的消息，查看 `message` 事件中 `UserMessage` 的 `content` 是否含有图片块，或查看 `claude_agent_sdk/_internal/message_parser.py` 中用户消息的分支。

解决之后：删去本条与参考中的说明；客户端可以直接用事件中的图片。
