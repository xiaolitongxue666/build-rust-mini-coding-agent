# 项目背景

本仓是用 Rust 按 Build Your Own Coding Agent 重建的学习用 harness。课用 Claude 词表，live 走 DeepSeek。

```bash
bash scripts/build.sh
bash scripts/check.sh
bash scripts/test.sh
bash scripts/test-lessons.sh
bash scripts/run.sh
bash scripts/run.sh 01
```

- 对课：[`follow_along/zh/`](../../follow_along/zh/00-introduction.md)
- 项目规则与记忆真源：`.agent/`
- 决策记忆：[`decisions.md`](decisions.md)
- 使用说明：根目录 [`README.md`](../../README.md)
