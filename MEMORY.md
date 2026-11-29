# Project Memory

This is a public, curated record of durable project decisions. Do not store private identity, secrets, financial details, access tokens, or internal company information.

## 2026-10-24 — Initial decisions
- The repository publishes our original, vendor-neutral agent work rules inspired conceptually by the community project *Karpathy-Inspired Claude Code Guidelines*.
- Keep Karpathy-style engineering discipline (think before coding, simplicity, surgical changes, verifiable goals) while adding user-outcome focus, history/constraints recall, authorized decision states, truthful verification, mainline control, and transferable learning.
- Separate universal instructions (`rules/`) from the repository's own contribution guidance (`AGENTS.md`) and the example project templates (`templates/`).
- English and Simplified Chinese are first-class; all public claims must remain testable and accurate.
- No automatic new-repository creation or public GitHub publication is implied by preparing these files.

## 2026-10-24 — Publication workflow lesson
- For multi-file initial releases via GitHub APIs, create one complete Git tree, commit it, update the branch ref, and verify the remote tree plus representative file contents. A successful intermediate API response is not proof that the publication completed; recover from partial failures against the actual branch state.

## 2026-11-29 — V4: 认知循环、版本纪律、护栏分级

- 新增 `rules/COGNITION.zh-CN.md`：五步一圈（分解 / 盲区扫描 / 检索 / 证伪 / 回述）+ 知识缺口六级检索顺序（本机 → GitHub 现成实现 → Context7 → 官方站 → GitHub issue → 通用搜索）。原因是此前体系只有"该做什么"，没有"怎么想"，模型缺知识时仍会凭记忆编 API。
- 新增 `rules/VERSIONING.zh-CN.md`：六条红线（纯加法 / 能力级回退 / PR 加本地测试 / 改前对齐 / 提交只含授权范围 / 不伪造放行）+ force push 写代价不写禁令 + 能力层与证据层共存的分工边界。
- 新增 `rules/GUARDRAILS.zh-CN.md`：护栏三级（强/中/弱）+ 新增护栏至少做到中 + 措辞写代价不写禁令 + 审计优先于新增。
- 新增 `INSTALL.zh-CN.md`：各客户端从本仓库取配置的三种接法。原则是规则正文只在本仓库，客户端入口只放指针。
- 新增 `CONSOLIDATION.md`：职责收敛表。防止再建一个做同样事情的仓库。
- `CONSTITUTION.zh-CN.md` 加第 11 节细则索引，正文不膨胀。
- **翻译缺口**：以上新增文件的英文版尚未补齐（`COGNITION.md` / `VERSIONING.md` / `GUARDRAILS.md` / `INSTALL.md` / `CONSOLIDATION.md` 待建）。按 `AGENTS.md` 允许的做法，此处显式记录缺口而非隐瞒。
- 教训来源：一份明确写着「不许破坏 baseline」的配置，照样看着一次整树回滚删掉五个能力，最短的一个隔 14 个 PR 才被发现。**规则只有文字没有可执行检查时会被悄悄破掉**，这是护栏分级存在的理由。

## 2026-11-29 — 学 MiniMax Code 的 AGENTS.md 与其源码实测

- **客户端硬限制**（源码实测，同类客户端的参照量级）：项目指导文件上限 32768 bytes，超出按 UTF-8 边界截断；**全局指导文件超限则整份不注入**（不是截断，是消失）；仅读工作区根目录，不向上找父目录、不读子目录、不展开引用；`CLAUDE.md` 与 `AGENTS.md` 并存时 `CLAUDE.md` 优先、`AGENTS.md` 被整份忽略；每轮重读，改完不用重启。
- **本机实测**：`~/.claude/AGENTS.md` 是 38043 bytes，超限 5.2 KB。这条把「入口必须精简」从审美偏好变成了硬约束——而且讽刺的是超限的恰是最该被读到的主库。
- 可复用的五种形态：
  1. **生成文件三列表**（文件 / 重新生成命令 / 由谁校验）—— 手改生成文件的隐性错误是「改了能跑，下次重新生成就无声丢失」
  2. **单一真相源三列表**（关注点 / 声明在哪 / 谁消费）—— 别处只读不抄
  3. **按动作写固定步骤**（加包 / 改导出 / 加测试 / 加验证关卡各怎么做）比罗列规则可执行
  4. **分支前缀按改动性质写，明确禁用 agent 名做前缀**（含 `codex/`）
  5. **报告「实际跑过的命令 + 明确未测的边界」**，并明说离线测试不构成线上服务或跨平台验收
- 已落地：`INSTALL.zh-CN.md` 加「各客户端的硬限制」节与自检命令；`templates/AGENTS.project.zh-CN.md` 加两张表 + 分支命名规则 + 完成定义加强。
