<!-- generated-from: .agent/rules/coding.md -->

# 编码规范

- 用户先自己读课，再让你实现。未点名的课不要写。先对课，再改代码。打开对应的 `follow_along/zh/NN-*.md` 和 byoharness 原章，按那一课的形状实现。
- 注释对课程页面。中文写「为什么」。文件头对应该章标题和原章链接。关键处标课号。不要写复述下一行的注释，不要删已有课号注释。
- 系统提示必须自称 DeepSeek 并写上当前模型名。模型看不见 `model=`。
- 官方 completions：`{base}/chat/completions`，不要再拼 `/v1`。`reqwest Policy::none()`，跟重定向会丢 Authorization。
- 循环只认 Send / Model / SetModel 与通用 Message / Block / ToolDef / Response。DeepSeekProvider 是唯一知道线协议的文件。Mock 的 next 必须 Arc 共享。
- 斜杠用 CommandCtx 不写 static。messages 切片是唯一真相，system 不进切片。压缩在 agent_loop 每轮开头。
- 工具 Registry + OnceLock；加工具只改 `tools/mod.rs` 一行。Definitions 按名排序。
- MCP：`mcp.json` 相对 cwd，缺文件不打日志。失败的 server 跳过。工具名加 server 前缀。登记在 `repl::run_repl`。退出时 `close`。
- `/model` 和子 agent 的 `set_system` 只换行为半边。
- 用量按每次请求的北京时间（固定 UTC+8）入账。未知模型显示「未知模型」。
- DeepSeek 磁盘缓存默认开启，请求里不加 `cache_control`。system 固定为第一条，工具按名字排序，压缩只改 `messages`。
- 只有本地 `write_file` 在落盘前给出统一 diff，仍是一次 y/n。MCP 写文件工具保持普通 `approve?`。diff 不回给模型。
- 一次少动文件。本课能跑、能 `bash scripts/check.sh` 即可。

