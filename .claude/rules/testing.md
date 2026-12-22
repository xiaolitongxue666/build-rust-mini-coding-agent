<!-- generated-from: .agent/rules/testing.md -->

# 测试规范

- 改完跑 `bash scripts/check.sh`（fmt + clippy + 总体测试 + 单课）。
- `bash scripts/test.sh` 跑总体 `cargo test`。`bash scripts/test-lessons.sh [NN]` 跑单课 example。
- `bash scripts/test-flow.sh` = `check.sh` + 键位手测清单。默认不读 API key、不打真实模型。
- 默认单测用 Mock / 纯逻辑，不依赖网络。MCP 默认测试用 `src/bin/mcp-stdio-fixture`，不拉 uvx。
- 管道 / `BYO_PLAIN_INPUT=1` 必须走 `stdin.lines()`。PgUp / 黄框审批 / 备用屏只能手测（`bash scripts/run.sh`）。
- 要门 + 真实读写时再 `bash scripts/test-flow.sh --live`。live 临时文件只放 `.local/`。

