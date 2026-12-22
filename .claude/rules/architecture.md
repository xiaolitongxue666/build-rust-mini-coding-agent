<!-- generated-from: .agent/rules/architecture.md -->

# 架构规则

- 本仓是 harness 学习项目：按 byoharness.dev 的课程序列，用 Rust 重建同一套分层。目标是看懂每根线，不是一次交付生产系统。
- 对照：betta-tech/byo-coding-agent。课程正文在 `follow_along/zh/`。
- 课是 Claude，跑的是 DeepSeek。原章用 Anthropic Messages 词表讲循环；本仓库 live 走 `https://api.deepseek.com/chat/completions`（默认 `deepseek-flash`）。课上的 Claude / `tool_use` 只留在注释和对课里，不要做成默认 live 客户端。
- 三个扩展点保持正交：`Provider`、`Tool` + `Registry`、`CompactionStrategy`。新能力优先挂进已有缝，不要另起一套平行抽象。
- 布局按 Cargo 包（`src/lib.rs` + `src/main.rs` + `examples/`），不要套 Go 的 `src/internal/`。`publish = false` + 模块默认私有。线协议 `chat` 用 `pub(crate)`。`api` 在依赖栈最底。
- 双入口、一份实现。单课小 demo 在 `examples/NN-<slug>.rs`；总体在 `src/main.rs`。共享循环/工具只写在 `src/` 库里，example 与 bin 只接线。
- `DelegateTool` 不进 `tools/`，以免 `tools → subagent → agent → tools`。子 agent 在接线层登记，不 `OnceLock`。
- TTY 整屏程序占界面。循环不 import `ui`。`println!` 进管子。审批走通道。管道 / `BYO_PLAIN_INPUT=1` 仍是 `stdin.lines()`。
- 第 13 课是收束，只有 `follow_along/zh/13-whats-next.md`。不写练习里的 web_fetch / CodeReview / 流式 / PermissionPolicy。第 19 课未点名不写。
- MCP 挂进已有 Registry，不另开一套工具循环。官方 SDK 是 `rmcp`，async 只留在 `src/mcp/`。
- cwd 的 `AGENTS.md` 拼进 system，不当用户消息。缺文件不打日志。不往上找，不热重载。
- 后学 `/goal` `/loop` `/graph` 在斜杠拦截，模板在 `loops/`，运行副本在 `.local/`。不改 `agent_loop`。不引入 LangGraph / LangChain。
- 项目 rules / memory / skills 真源是 `.agent/`。`AGENTS.md` 是短入口。投影由 agent-config 的 `scripts/sync-project-agent.sh` 生成，不要手改生成物。
- 决策与例外见 `.agent/memory/decisions.md`。

