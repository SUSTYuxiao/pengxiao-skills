# 复杂工程分层与触发增强：症状词触发与防膨胀软规则

状态：active
范围：docs-notes v0.6.0 对 `SKILL.md`、`references/DOCS_NOTES.md`、`references/agents-reference.md`、`references/maintenance.md` 的触发增强、复杂工程分层软规则与 v0.5.0 自漂移修复；不涉及四份写作专项参考与 Trellis 退出流程
核验日期：2026-12-23

证据：
- 既有基线 `7a123a5` 下 `skills/docs-notes/SKILL.md`、`references/DOCS_NOTES.md`、`references/agents-reference.md`、`references/maintenance.md` 现状核对：
  - `SKILL.md` frontmatter `description` 仅含"接入/更新/显式整理/迁移/维护"正式动词，缺少用户日常反馈的症状与排查表达，容易在高频整理/漂移诊断场景漏触发；
  - v0.5.0 存在三处自漂移：`SKILL.md` 目录树漏列 `trellis-migration.md`，正文与接入流程未同步 `doc-note/` 统一目录模式与平铺模式选型，`agents-reference.md` 第 14、18 行误标"无 lesson 版本"但模板实际含可选 `LESSONS.md` 行；
  - 中大型复杂工程高频迭代后，容易出现单份入口混入正文/细则、易变事实（版本号/计数/环境状态）多头双写、`docs/` 计划项落地后滞留、`notes/index.md` 活跃与已替代链接混杂，以及日常任务顺带发现漂移时缺乏低成本收口提示。
- 既有设计底线：`note-主路由收窄为接入整理与维护.md`、`note-活跃note修订与单一权威位置.md`、`note-顶层克制判据.md`、`note-skill接入完整结构与更新所有权.md`、`note-统一目录模式doc-note.md`。

问题：在不退回"日常写作触发源 skill"、不设硬字数门槛、不建状态子目录与零自动化脚本的前提下，如何同时改善低触发率与中大型工程文档膨胀问题？

结论：v0.6.0 沿四处做克制增强——
1. **`SKILL.md`**：扩充 `description` 的自然语言症状与排查触发词，明确不接管普通日常文档写作；补齐目录树 `trellis-migration.md` 并修正分发说明，同步统一目录/平铺两模式选型与接入流程，主路由补入漂移与结构臃肿排查口径。
2. **`references/DOCS_NOTES.md`（`v0.6.0`）**：补充易变事实单一权威、计划退出与顺带校准、入口纯路由与子域拆分软判据、`notes/index.md` 冷热分区（可选单份历史索引 `notes/history.md`），并在禁止事项重申不建状态子目录、不设硬字数/行数门槛。
3. **`references/agents-reference.md`（`v0.6.0`）**：修正"无 lesson 版本"误标；强化平铺与 `doc-note/` 两份短模板（保持含可选 lesson 行共 5 条、删后 4 条），透传分层阅读、何时先查 `DOCS_NOTES.md` 与低成本整理提醒句；明确自维护 skill 副本除删除托管标记外还要去掉标题与提醒句中的上游 `docs-notes` 技能名指针。
4. **`references/maintenance.md`**：新增"复杂工程体检清单（按需核对）"，覆盖入口臃肿拆分、易变事实收口、计划退出与散落历史报告归位、`notes/index.md` 冷热分区、托管块与锚点完整性核验，并同步静态检查项。

遵循既有底线的取舍：
- **不退回日常写作触发**：目标日常写作仍只依赖自带 `DOCS_NOTES.md` 与 `AGENTS.md`，`SKILL.md` 仅在接入/更新、显式整理、漂移诊断、迁移与维护自身时触发。
- **结构软判据替代硬阈值**：用"跨多子域、混入大段正文、需整篇通读才能定位"替代字数/行数上限，避免机械拆文档。
- **索引分区替代状态目录**：用 `notes/index.md` 分段或单份 `notes/history.md` 管理冷热历史，不引入 `archived/`、`implemented/` 等状态子目录。
- **零自动化与自维护纯净化**：不新增脚本、hooks 或 CI；其他 skill 自有副本继续删除全部托管标记、版本与上游技能名指针，保持单通道 Git 维护。

失效条件：
- 若扩充症状词后导致普通日常文档写作被宿主高频误触发 `docs-notes`，需收紧 `description` 边界或调减症状词。
- 若中大型工程按上述软判据整理后仍反复出现入口膨胀、多头双写或历史失控，或用户明确要求引入自动检查/新目录形态，再行重议。
