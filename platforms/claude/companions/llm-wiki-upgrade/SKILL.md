---
name: llm-wiki-upgrade
version: 1.1.1
description: |
  升级 llm-wiki 到最新版本。从 GitHub 拉取最新代码并通过官方 install.sh 升级核心主线。
  网页、X、微信公众号、YouTube、知乎自动提取依赖默认不刷新；需要时再显式开启。
  触发词：upgrade llm-wiki、更新 llm-wiki、llm-wiki 升级、llm-wiki update
allowed-tools:
  - Bash
  - Read
---

# /llm-wiki-upgrade

升级 llm-wiki skill 到最新版本。

## 升级流程

### Step 1：探测实际安装目录并读取当前版本

llm-wiki 可能装在共用 user 级（`$HOME/.agents/skills/llm-wiki`，DSH 与 Claude Code 都读这里）、DSH user 级（`$HOME/.dsh/skills/llm-wiki`）、project/vault 级（`<项目根>/.agents/skills`、`<项目根>/.dsh/skills`，或旧布局 `.claude/skills`），也可能只经 `$HOME/.claude/skills/llm-wiki` 软链可达。这里自适应探测真实路径，后续所有步骤都基于它。`CLAUDE_PROJECT_DIR` 在 Claude Code 与 DSH 的 Bash 工具里通常为空，所以用「从当前工作目录逐级向上查找」兜底，找不到再回退 user 级。

```bash
SKILL_DIR=""
# 1) 共用 agents 根（DSH 与 Claude Code 都读；本机实际安装位置）
[ -f "$HOME/.agents/skills/llm-wiki/CHANGELOG.md" ] && SKILL_DIR="$HOME/.agents/skills/llm-wiki"
# 2) DSH user 级
if [ -z "$SKILL_DIR" ] && [ -f "$HOME/.dsh/skills/llm-wiki/CHANGELOG.md" ]; then
  SKILL_DIR="$HOME/.dsh/skills/llm-wiki"
fi
# 3) 从当前工作目录逐级向上找 project 级（覆盖会话在 vault 子目录的场景）
if [ -z "$SKILL_DIR" ]; then
  _d="$PWD"
  while [ "$_d" != "/" ]; do
    for _rel in ".agents/skills/llm-wiki" ".dsh/skills/llm-wiki" ".claude/skills/llm-wiki"; do
      if [ -f "$_d/$_rel/CHANGELOG.md" ]; then
        SKILL_DIR="$_d/$_rel"
        break 2
      fi
    done
    _d="$(dirname "$_d")"
  done
fi
# 4) 回退 Claude Code user 级（可能是指向 agents 根的软链）
if [ -z "$SKILL_DIR" ] && [ -f "$HOME/.claude/skills/llm-wiki/CHANGELOG.md" ]; then
  SKILL_DIR="$HOME/.claude/skills/llm-wiki"
fi
OLD_VERSION=$(grep -m1 "^## v" "$SKILL_DIR/CHANGELOG.md" 2>/dev/null | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+' | head -1 || echo "unknown")
SKILL_DIR_REAL="$(cd "$SKILL_DIR" 2>/dev/null && pwd -P)"
case "$SKILL_DIR_REAL" in
  "$HOME/.agents/skills/"*|"$HOME/.dsh/skills/"*) PLATFORM="dsh" ;;
  *) PLATFORM="claude" ;;
esac
echo "CURRENT_VERSION=$OLD_VERSION"
echo "SKILL_DIR=$SKILL_DIR"
echo "SKILL_DIR_REAL=$SKILL_DIR_REAL"
echo "PLATFORM=$PLATFORM"
```

如果 `SKILL_DIR` 为空（四个候选都没找到带 `CHANGELOG.md` 的 llm-wiki），告知用户尚未安装 llm-wiki，停止流程。

### Step 2：Clone 最新版本到临时目录

```bash
TMP_DIR=$(mktemp -d)
git clone --depth 1 --branch my-custom https://github.com/7willzz/llm-wiki-skill.git "$TMP_DIR/llm-wiki-skill" 2>&1
echo "CLONE_EXIT=$?"
```

如果 clone 失败（`CLONE_EXIT` 非 0），告知用户网络问题，停止流程。

### Step 3：读取新版本号

```bash
NEW_VERSION=$(grep -m1 "^## v" "$TMP_DIR/llm-wiki-skill/CHANGELOG.md" 2>/dev/null | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+' | head -1 || echo "unknown")
echo "NEW_VERSION=$NEW_VERSION"
```

如果 `OLD_VERSION == NEW_VERSION`，告知用户已是最新版本，清理临时目录后结束：

```bash
rm -rf "$TMP_DIR"
```

### Step 4：执行官方升级

从临时目录（带 `.git`）执行 `install.sh --upgrade`。用 Step 1 打印的 `SKILL_DIR_REAL` 与 `PLATFORM` 代入：`--target-dir` 必须是真实目录，不能传 `~/.claude/skills/llm-wiki` 这类软链，否则 `copy_item()` 的 `rm -rf` 会穿过软链；`PLATFORM=dsh` 时安装器解析到 `~/.agents/skills`。

注意：默认升级只更新知识库核心主线，不主动刷新网页、X、微信公众号、YouTube、知乎自动提取所需的可选依赖。

```bash
bash "$TMP_DIR/llm-wiki-skill/install.sh" --upgrade \
  --target-dir "$SKILL_DIR_REAL" --platform "$PLATFORM" 2>&1
echo "UPGRADE_EXIT=$?"
```

如果 `UPGRADE_EXIT` 非 0，告知用户升级失败，展示关键信息，清理临时目录后停止流程。

安装器的 `scripts/` 是整目录替换。仓库里不带的平台侧 hook（例如 Kimi Code 的 `hook-session-start-kimi.sh`，通常备份在 `~/.kimi-code/hooks/`）会在升级后消失；若本机存在该备份，升级成功后补回：

```bash
[ -f "$HOME/.kimi-code/hooks/hook-session-start-kimi.sh" ] && \
  cp "$HOME/.kimi-code/hooks/hook-session-start-kimi.sh" "$SKILL_DIR_REAL/scripts/"
```

### Step 5：清理临时目录

```bash
rm -rf "$TMP_DIR"
```

### Step 6：展示更新内容

读取 `$SKILL_DIR/CHANGELOG.md`，提取 `OLD_VERSION` 到 `NEW_VERSION` 之间的变更，提炼 3-5 条用户最关心的变化。

如果新版包含“默认只装核心主线 / 可选提取器显式开启”这类变化，要明确告诉用户：

- 现在默认升级不会主动刷新网页、X、微信公众号、YouTube、知乎自动提取能力
- 如果用户需要这些自动提取能力，可以继续执行：

```bash
bash "$SKILL_DIR_REAL/install.sh" --upgrade --target-dir "$SKILL_DIR_REAL" --platform "$PLATFORM" --with-optional-adapters
```

输出格式：

```text
llm-wiki $NEW_VERSION 升级完成（从 $OLD_VERSION）

更新内容：
- [变化1]
- [变化2]
- ...

如果需要开启或刷新网页 / X / 微信公众号 / YouTube / 知乎自动提取功能，可以告诉我执行带 --with-optional-adapters 的升级。
```
