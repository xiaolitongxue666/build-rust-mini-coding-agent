# build-rust-mini-coding-agent

用 Rust 按 Build Your Own Coding Agent 重建的学习用 harness。课是 Claude，跑的是 DeepSeek。

项目布局真源是 [`.agent/`](.agent/)：规则 `.agent/rules/`，记忆 `.agent/memory/`，技能 `.agent/skills/`。会话开始读本文件、`.agent/rules/`、`.agent/memory/project.md`、`.agent/memory/decisions.md`。`progress.md` / `failures.md` / `discoveries.md` 按需读。根 [`PROJECT_MEMORY.md`](PROJECT_MEMORY.md) 只指向决策记忆。

## 入口

```bash
bash scripts/check.sh
bash scripts/test.sh
bash scripts/test-lessons.sh
bash scripts/run.sh
bash scripts/run.sh 01
```

- 使用说明：[`README.md`](README.md)
- 对课：[`follow_along/zh/`](follow_along/zh/00-introduction.md)
- 读完第 N 课才实现第 N 课

## Agent 行为

1. 与用户交互使用中文。
2. 决策只写 `.agent/memory/decisions.md`。
3. 投影文件不要手改。
