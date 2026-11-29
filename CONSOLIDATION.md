# 职责收敛表 CONSOLIDATION｜谁管什么，不重复

修这套东西最容易犯的错是"再建一个仓库"。本文件是防重复的登记表：**做任何相关的新东西之前，先看这里有没有已有落点。**

## 1. 分层职责

| 层 | 管什么 | 落点 | 形态 |
|---|---|---|---|
| **规则（本仓库）** | 怎么做、怎么想、怎么算做完 | `agent-work-constitution` | Markdown，vendor-neutral |
| **执行力** | 把规则变成可拒的状态码 | `vibeguard`（护栏内核） / `deterministic-codex-tools`（证据绑定 CLI） | 代码 |
| **能力库** | 具体任务的方法论与脚本 | `skill-hub` | Skill |
| **审计** | 对已交付的东西做证据审计 | `prism` | 流程 + 产物 |
| **分发** | 把工具装进各 Agent | `agent-deploy-hub` / `rekit` | 安装器 |
| **上游参考** | 别人的成熟框架 | `ECC` / `superpowers` / `REA-Prompts` | 只读参考，不改造 |

判据：**如果一句话能说清"没有它，某类错误会重复发生吗"，回答不了就不该新建仓库。**

## 2. 每个仓库的边界

### agent-work-constitution（本仓库）
通用、vendor-neutral 的规则与纪律。不装代码、不含项目私有上下文、不含本机路径。

**进**：认知循环、版本纪律、护栏分级、验证分级、授权状态机、Karpathy 四项纪律、记忆与学习晋升。
**不进**：某技术栈的坑（属项目自己的 AGENTS.md）、某客户端的 token 策略、本机配置、业务上下文。

### vibeguard
护栏内核。把规则变成可执行的状态机（init → 立项 → 契约 → 环境 → 票 → 验收 → 裁判 → 提交 → 交接 → 冷启动）。

**与本仓库的关系**：本仓库说"该有机械校验"，vibeguard 提供校验。规则不重复它的实现细节。

### deterministic-codex-tools
证据绑定层。`check --run` 把结果绑定 source/engine/head/branch 四个 hash，HEAD 一变旧证据立刻失效；`gate` 保守阻断；`review-import` 的 `identityVerified` 恒为 false。

**与本仓库的关系**：本仓库 `VERSIONING.md` 的"证据层"就是它。

### skill-hub
能力库。具体任务的操作面方法论（怎么写口播、怎么部署、怎么逆向）。是 skill 层的单一真相源。

**与本仓库的关系**：本仓库只放"所有任务都适用"的，某个任务独有的方法论进 skill-hub。

### prism
证据审计与产品规划入口。对已交付的东西做独立审计。

**不进**：通用规则。审计用的判据可以引用本仓库，不复制。

### agent-deploy-hub / rekit
把工具链装进各 Agent（MCP、skill、CLI 软链）。是**分发层**。

**与本仓库的关系**：本仓库被它分发。它不需要知道规则内容，只需要知道文件在哪。

### ECC / superpowers / REA-Prompts
上游参考。学习它们的分层方式（`rules/common` + 按栈切分、`SOUL.md` 极短、hooks 是代码、写代价不写禁令）。

**不提 PR、不开 issue**（除非本组织协同仓）。要用的部分提炼进本仓库并注明出处与 pin 的 commit。

## 3. 已合并 / 待处置

| 仓库 | 状态 | 处置 |
|---|---|---|
| `agent-engineering-governance` | 空仓库，名字与本仓库重叠 | **已删除（2026-11-29）**。不新建第三份规则 |
| `agent-work-constitution` | 本仓库，V4 | 唯一规则落点 |
| `vibeguard` / `deterministic-codex-tools` | 可执行层 | 保持独立，被本仓库引用 |
| `skill-hub` | 能力层 | 保持独立 |

## 3.1 名字相近但不是一回事

| 仓库 | 管什么 | 与本仓库的关系 |
|---|---|---|
| `agent-work-constitution`（本仓库） | **单个 Agent 的行为规则**：该做什么、怎么想、怎么验证 | — |
| `agent-constitution` | **多个 Agent 的协作框架**：3–10 个 Agent 异步开发同一项目怎么不打架（`ARCHITECTURE` / `CONTRACT` / `TASKS` / `VISION` / `PROGRESS`） | 互补。协作框架里的每个 Agent 各自守本仓库的规则 |

两个名字都叫「constitution」，但一个管「我该怎么做」，一个管「我们怎么不打架」。**不要因为名字像就合并**，会因为职责不同而互相污染。

## 4. 新增之前的三个问题

1. **已有落点吗？** 第 1 节的表里有没有能装下它的层。
2. **是规则还是代码？** 规则进本仓库，代码进执行层。混着放会让两边都变难维护。
3. **它需要"没有它就重复犯错"的理由吗？** 说不出具体错误场景的，先不建。
