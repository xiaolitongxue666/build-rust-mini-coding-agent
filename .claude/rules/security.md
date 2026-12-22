<!-- generated-from: .agent/rules/security.md -->

# 安全约束

- 写代码、`scripts/build.sh`、默认 `scripts/test.sh`、`scripts/check.sh`、默认 `scripts/test-flow.sh` 不读 API key、不打真实模型。
- 只有 `scripts/run.sh`、`scripts/test-flow.sh --live`、`RUN_LIVE=1 scripts/test.sh` 才加载 DeepSeek 密钥。只读当前环境 `$HOME`：环境变量 → `~/.dsh/.credentials.yaml` → `~/.dsh/.env` → `~/.pi/agent/auth.json`。密钥不进仓库。
- 每个 OS、每个 WSL distro 各自一套 `$HOME`、toolchain、`~/.dsh` / `~/.pi`。禁止从 WSL 读/写 `/mnt/c`、`C:\`、Windows 用户目录里的密钥或配置；禁止从 Windows 写 WSL `/home`。
- `:7890` 只是网络出口，不是把两套家目录拼在一起。
- live 临时文件只放 `.local/`（gitignore），不要写进仓库根。历史文件写当前 `$HOME/.rustbyo_harness_history`。
- 除用户明确要求外，不 commit、不 push。

