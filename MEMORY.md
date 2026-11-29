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
- 教训来源：一份明确写着「不许破坏 baseline」的配置，照样看着一次整树回滚删掉五个能力，最短的一个隔了 14 个 PR 才被发现。**规则只有文字没有可执行检查时会被悄悄破掉**，这是护栏分级存在的理由。
