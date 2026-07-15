# Chinese resume and interview output rules

## Writing rules

- Use natural, professional Chinese and one core value per bullet.
- Default to 2-4 dense bullets suitable for a one-page resume.
- Shape each bullet as `强动词 + 关键问题/任务 + 技术行动 + 可验证结果或影响` without printing STAR labels.
- Name technology only where it explains the action or constraint. Avoid adjective stacking, generic praise, and AI-like slogans.
- When no metric is proven, state a concrete capability, boundary, risk reduction, test gate, or compatibility result instead of a number.
- Match verbs to attribution: `独立实现` and `主导` require strong evidence; otherwise use `负责`, `参与`, `协同完成`, or team-level wording.
- A conservative version lowers attribution/effect strength. An enterprising version may foreground stronger A-grade evidence, but may not add facts.
- For projects with several related contributions, lead with one concise, evidence-backed contribution overview, then expand the strongest 2-4 highlights. The overview must summarize only claims supported by the detailed bullets and must not introduce a broader ownership claim.
- Order detailed bullets by resume value, not chronology or PR number: prioritize core-path impact, technical difficulty, demonstrated judgment, personal attribution strength, and target-role relevance. Treat evidence grade and attribution as hard gates; a technically central team feature does not outrank a strongly attributable contribution unless the user's bounded part remains explicit.
- Prefer media/rendering/data-flow/architecture work over peripheral fixes when it demonstrates a harder constraint and stronger role signal. Keep lower-level maintenance such as isolated copy or locale fixes only when it adds distinct evidence or fills available space.
- Treat `项目背景` and `个人负责` as optional orientation blocks, not mandatory filler. After evidence scanning, recommend and ask whether to include them when they help an interviewer understand the problem and the user's boundary faster than the bullets alone.
- Limit `项目背景` to 1-2 sentences covering the user/problem, product capability, and one essential system constraint. Do not copy README marketing, list features, claim market position, or exceed evidence grade B without corroboration.
- Limit `个人负责` to one sentence or at most three compact responsibility phrases. Derive it only from attributable A-grade boundaries, use the allowed contribution label, and distinguish owned modules from adjacent team systems. Never infer ownership from repository ownership, commit volume, dependency use, or broad participation.
- Keep orientation blocks and detailed bullets non-duplicative: background explains why the project exists; personal responsibility defines scope; contribution overview summarizes the verified change portfolio; detailed bullets prove the hardest actions and results. Remove a block when it repeats another or crowds out stronger evidence.
- Build a product capability map before drafting. Check at least: `核心任务闭环`, `输入/输出或创作模式`, `历史记录/内容沉淀`, `配置/模型/权限`, `首启/onboarding`, `平台集成`, and `交付/自动更新`. Add or remove categories to fit the product, but never skip a category merely because it is less technically difficult.
- For each mapped capability, record `用户价值 | current-state evidence | status`. Status must be one of `current`, `removed`, `UI-only`, `dependency-only`, or `unverified`. Mention only `current` capabilities in the project background or positioning.
- Derive positioning with `目标用户/场景 + existing alternative or friction + complete capability journey + differentiating value`. Keep it to one sentence and prefer a concrete workflow improvement over labels such as “AI-powered”, “all-in-one”, or “industry-leading”.
- Separate product breadth from resume highlights: the background may summarize the complete current journey, while detailed bullets still select the 2-4 strongest evidence-backed decisions. Preserve important breadth such as history, settings, onboarding, privacy, or updates in the background when it materially explains product completeness; do not force every feature into a technical bullet.
- Add `技术栈：...` as the first content line of every project entry, before `项目背景`. Use Chinese enumeration commas (`、`) with no trailing punctuation list and normally keep 4-7 items.
- Rank stack items by project relevance: core framework/runtime first, then primary language or rendering/native boundary, then essential storage or communication technology. Adapt the order to the project rather than using a fixed frontend/backend sequence.
- Include only stack items that help an interviewer understand the architecture or strongest contribution. Exclude minor libraries, component kits, icons, CSS helpers, build/lint/format tools, test utilities, generic protocols, incidental plugins, and technologies used only in a narrow leaf feature. Do not list both a broad category and its trivial sub-tools merely to increase count.

## Required output

### A. 项目事实摘要

State the positioning value, current product capability map, problem, stack, architecture/core modules, user responsibility, repository/ref/time scope, and evidence coverage. Separate fact from inference, and call out removed/UI-only/dependency-only/unverified capabilities that are tempting to overclaim.

### B. 候选亮点池

Use a table with: `亮点 | 技术难度 | 岗位相关性 | 个人贡献 | 证据等级 | 安全证据来源 | 是否推荐写入`. Include rejected but tempting claims when useful for auditability.

### C. 最终简历版本

Provide project name, one-line positioning, a first-line `技术栈：A、B、C` summary, and paste-ready bullets. Record the user's choice on optional `项目背景` and `个人负责` blocks; if unanswered, provide a recommendation but keep the compact default limited to blocks that materially improve comprehension. When the project has multiple substantial contributions, use one `贡献总览` bullet followed by 2-4 detailed bullets ordered by technical and role value; omit the overview when it would merely repeat a single contribution. Include a general version and target-role/JD version. Add conservative/enterprising variants only when uncertainty makes the distinction useful; neither may invent evidence.

### D. STAR 证据表

Use `Situation | Task | Action | Result | Evidence | Grade | Confirmation needed`. STAR is analysis material, not resume prose. Results may be qualitative when that is all evidence supports.

### E. 面试材料

Provide a 30-second introduction, a structured 3-minute introduction, 5-10 likely questions with answer points, attribution/knowledge risk points, and focused topics to study. Flag any answer that depends on user confirmation.

### F. 投递建议

State best-fit directions, JD matches when supplied, current description gaps, and the most valuable measurable evidence to collect. Without a target role, recommend exactly three directions and cite reasons.

### G. 真实性审计

List four groups: `可以直接写`, `需要用户确认`, `不建议写`, `明确禁止写`. Every final bullet must map to the A/B/C/D ledger. Explicitly reject fabricated metrics, false ownership, dependency-as-implementation, and unsupported business impact.

## One-round questions

Ask no more than five after scanning. For each use:

`问题 | 为什么需要 | 如何查找/测量 | 不回答时的保守写法`

Prioritize identity/ownership, actual responsibility boundary, deployment/use status, measured before/after result, the hardest decision, and the optional presentation choice for `项目背景` / `个人负责`. Do not ask for factual information already discoverable from safe repository evidence; presentation preference may still be asked once when it changes the final resume structure.
