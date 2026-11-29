# 客户端接入 INSTALL｜任何 Agent 都从这里取全局配置

本仓库是**单一真相源**。各客户端不保存规则正文，只保存指向本仓库的入口。

## 0. 原则

```
规则正文       只在本仓库
客户端入口     一行指针 + 少量本机独有配置
常驻层         profiles/COMPACT.md（约 1KB）
全量细则       rules/*.md（按需读取）
```

客户端不是分层的正确维度。规则是给任务用的，不是给客户端用的。按客户端各写一份副本，必然再次分叉 —— 而且分叉的规律是「最像主库的那份最弱」，因为主库被当模板、副本被当「我得在此加一条」的现场。

## 1. 接法一：软链（推荐，改一处全端生效）

主库放在固定位置，各客户端入口软链过去：

```bash
HUB="$HOME/.agent-rules"          # 任意固定位置
git clone <本仓库> "$HUB"

# Claude Code
ln -sfn "$HUB/rules/CONSTITUTION.zh-CN.md" "$HOME/.claude/CONSTITUTION.md"

# Codex
ln -sfn "$HUB/rules/CONSTITUTION.zh-CN.md" "$HOME/.codex/CONSTITUTION.md"

# 其他按各自发现机制放到位后软链
```

软链后**必须实测一次新会话能加载**，不能只看文件在。各客户端发现机制不同（有的读 `CLAUDE.md`、有的读 `AGENTS.md`、有的读 `rules/*.mdc`、有的支持 `@import`）。

## 2. 接法二：导入聚合器

有的客户端支持在入口文件里 `@import` 其他文件。这种最省事 —— 入口只写导入行：

```
@CONSTITUTION.md
@COGNITION.md
@VERSIONING.md
@GUARDRAILS.md
```

改仓库，全端跟着变。

## 3. 接法三：纯复制（不推荐，仅在无法软链时）

只能复制时，**必须记录 pin 的 commit**，并在本机入口顶部写一行出处：

```
来源：<仓库> @ <commit sha>，本地改动记在下方「本机差异」章节
```

没有 pin 的复制等于制造下一个分叉。

## 4. 本机独有内容放哪

客户端专属或机器专属的东西**不要写进本仓库**：

- 该客户端独有的 token 预算策略、专有 hook 格式
- 本机路径、密钥位置
- 具体项目的技术栈坑（这些属于项目自己的 `AGENTS.md`）

留在客户端自己的入口文件里，用指针引用本仓库通用层。

## 5. 接入后自检

```bash
# 一、入口是不是软链（lrwx 才对，-rw- 说明还是独立副本）
ls -la <每个客户端入口>

# 二、关键护栏词在不在
for f in <所有入口>; do
  printf '%-38s %s\n' "$f" "$(grep -ciE 'force push|强推|reset --hard|add -A' "$f")"
done

# 三、新会话真跑一次，确认加载到
```

第三项是唯一有效验证。前两项只能证明文件到位，不能证明客户端读了它。
