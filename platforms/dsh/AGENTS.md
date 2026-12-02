# DeepSeek Harness 入口

<!-- llm-wiki context: 如有知识库，优先查阅 wiki/index.md -->

这是 DSH 的薄入口文件。共享说明看 [../../README.md](../../README.md)，核心能力看 [../../SKILL.md](../../SKILL.md)。

## DSH 应该怎么装

执行：

```bash
bash install.sh --platform dsh
```

默认安装位置是 `~/.agents/skills/llm-wiki`，与 Claude Code 的 `~/.claude/skills/llm-wiki` 软链共用同一份。DSH 的 `dsh-skill-filesystem` 会扫描这个根（`user-agents`，rank 500），不需要再复制到 `~/.dsh/skills`。

如果你还需要网页 / X / 微信公众号 / YouTube / 知乎自动提取，再执行：

```bash
bash install.sh --platform dsh --with-optional-adapters
```

升级：

```bash
bash install.sh --upgrade --platform dsh
```

或在 DSH 里用 `/llm-wiki-upgrade`；它会按真实路径判定平台，`agents` 根走 `--platform dsh`。

## DSH 的发现顺序

DSH 按 rank 合并这些本地根，重名时 rank 小的赢：

| Rank | 来源 | 根目录 |
|---|---|---|
| 100 | `project-dsh` | `<项目根>/.dsh/skills` |
| 200 | `project-agents` | `<项目根>/.agents/skills` |
| 300 | `custom` | `Config.customSkillDirs` |
| 400 | `user-dsh` | `~/.dsh/skills` |
| 500 | `user-agents` | `~/.agents/skills` |

`llm-wiki` 装在 `~/.agents/skills`，只要项目 `.dsh/skills` 没有同名遮蔽占位，就会出现在会话的 skill 目录里。不要把它复制进 `~/.dsh/skills`——那会变成两份需要同步的副本。

## 闸门

DSH 默认不执行 Claude Code 的 `PostToolUse` / `Stop` hooks。vault 侧闸门按 `CLAUDE.md` 的「其他入口」口径手动跑：

```bash
bash .scripts/format-lint.sh . <页面>
bash .scripts/lint-all.sh
```

需要自动闸门时，可以在 DSH profile 里挂 `@deepseek-ai/dsh-hooks-claude-code`，把 `configPath` 指向 `.claude/settings.local.json`；该包是实验能力，先单独验证工具名 matcher 与 DSH 工具名是否对齐。
