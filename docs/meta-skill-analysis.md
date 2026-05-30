# Meta-skill 分析报告

本文基于 `references/meta-skills/` 中已收集的 meta-skill 资料，分析各实现的设计哲学、执行流程、设计深度与设计巧思，并提炼适合本项目 `skill-smith` 的共性范式与约束。

## 资料范围

本次分析覆盖以下资料：

| 来源 | 本地路径 | 角色 |
| --- | --- | --- |
| Anthropic `skill-creator` | `references/meta-skills/anthropic-skill-creator/SKILL.md` | 评测驱动的 skill 创建与迭代流程 |
| OpenAI `skill-creator` | `references/meta-skills/openai-skill-creator/SKILL.md` | Codex 语境下的简洁、渐进披露与资源组织 |
| oakoss `meta-skill-creator` | `references/meta-skills/oakoss-meta-skill-creator/SKILL.md` | Agent Skills open standard 的结构化规范 |
| daymade `skill-creator` | `references/meta-skills/daymade-skill-creator/SKILL.md` | 实战经验萃取、wrapper skill、发布治理 |
| getsentry `skill-writer` | `references/meta-skills/getsentry-skill-writer/SKILL.md` | source-backed synthesis 与路由式 reference 架构 |
| getsentry `skill-scanner` | `references/meta-skills/getsentry-skill-scanner/SKILL.md` | skill 安全审计与供应链风险分析 |

## 逐个分析

### Anthropic `skill-creator`

**设计哲学**

Anthropic 的版本把 skill 当成可实验、可度量、可迭代的工程产物，而不是一次性提示词。它的核心问题不是“怎样写一份说明”，而是“怎样证明这份说明能让另一个 agent 在真实任务中做得更好”。

这种哲学天然偏向 evaluation-driven development。skill 草稿只是起点，真正的质量来自测试提示词、baseline 对照、用户反馈和多轮改写。

**执行流程**

主流程可以概括为：

1. 捕获用户意图和使用场景。
2. 写出 skill 草稿。
3. 创建 2-3 个真实测试 prompts。
4. 对每个 prompt 同时运行 with-skill 和 baseline。
5. 在运行期间起草可量化 assertions。
6. 聚合 benchmark，打开 review viewer。
7. 读取用户反馈，改写 skill。
8. 重复迭代，必要时扩大测试集。
9. 额外优化 description 触发率。

**设计深度**

它最强的是行为评测闭环。它不仅检查 skill 文件结构，还要求比较有无 skill 的输出差异，记录 token、时间、pass rate，并通过 viewer 收集人类反馈。

相对薄弱的是外围治理：安全扫描、脱敏、跨平台分发、许可证边界等内容不是主轴。

**设计巧思**

- with-skill 和 baseline 必须在同一轮启动，减少时序和环境偏差。
- 跑 eval 时不空等，而是并行编写 assertions。
- description 优化被单独作为一套触发评测问题处理，包括 should-trigger、should-not-trigger、训练集和 held-out 测试集。
- 改写 skill 时强调从反馈中抽象通用原则，避免为少数 eval 样例写特判。
- 强调“解释 why”优于堆叠强硬的 MUST / NEVER，这更符合 LLM 的泛化方式。

### OpenAI `skill-creator`

**设计哲学**

OpenAI 的版本把 skill 看作 Codex 的按需加载知识包。首要约束是上下文经济性：Codex 本身已经很强，skill 只应该补充非显然、稳定复用、执行时真正需要的知识。

它强调 progressive disclosure：触发前只暴露 metadata，触发后加载 `SKILL.md`，更重的资料放在 `references/`、`scripts/`、`assets/` 中按需使用。

**执行流程**

主流程为：

1. 用具体例子理解 skill。
2. 规划可复用内容：scripts、references、assets。
3. 用初始化脚本生成 skill 目录。
4. 先实现可复用资源，再写 `SKILL.md`。
5. 生成或更新 `agents/openai.yaml`。
6. 运行 quick validation。
7. 基于真实使用继续迭代。

**设计深度**

它在结构组织和运行时信息经济上很成熟，尤其是：

- `SKILL.md` 与 bundled resources 的职责边界。
- `agents/openai.yaml` 这种面向 UI 的元数据。
- 命名、描述、初始化和验证脚本。
- 避免无价值文档膨胀。

它的行为评测不如 Anthropic 版本深入，没有把 A/B eval、review viewer、benchmark 作为主循环。

**设计巧思**

- “自由度匹配风险”：开放任务用原则，半固定任务用伪代码或模板，脆弱任务用确定性脚本。
- 明确禁止 README、CHANGELOG、安装指南等不服务运行时的文档噪声。
- 建议先写可复用资源，再写 `SKILL.md`，避免只写抽象流程。
- 把 `description` 定义为触发接口，所有“何时使用”必须在 frontmatter 中出现。

### oakoss `meta-skill-creator`

**设计哲学**

oakoss 的版本是标准优先、可移植优先。它关注 Agent Skills open standard 下最小、清晰、可验证、跨 agent 兼容的结构。

它不像 Anthropic 那样以行为评测为核心，也不像 daymade 那样追求完整实战治理，而是更像一份规范化的 authoring contract。

**执行流程**

主流程很短：

1. 创建 skill 目录和 `SKILL.md`。
2. 写 name 和 trigger-rich description。
3. 写固定结构：Overview、Quick Reference、Common Mistakes、Delegation、References。
4. 将代码例子和详细资料抽到 `references/`。
5. 使用 validator 校验。

**设计深度**

规范层面深，执行层面轻。它对 frontmatter、命名、文件尺寸、reference frontmatter、禁止深层引用、代码块语言标识等约束拆得很细。

它不太解决“怎样从一个人的经验中萃取方法论”，也不深入处理“如何证明 skill 真的带来行为提升”。

**设计巧思**

- `SKILL.md` 被设计成 lean index，而不是百科全书。
- Quick Reference 和 Common Mistakes 表格让运行时信息密度很高。
- reference 文件也要求 frontmatter，提高可发现性和路由质量。
- 明确区分 open standard 字段和 Claude Code 扩展字段，避免无意识平台锁定。

### daymade `skill-creator`

**设计哲学**

daymade 的版本最接近“实战经验萃取器”。它的基本判断是：skill 的核心价值不在公共资料，而在用户自己的方法论、失败记录、调试经验和已经验证过的工作流。

公共资料、现成 SDK、MCP、API 文档都只是基础设施。高质量 skill 应该把用户付过代价得到的经验沉淀下来，防止未来 agent 重走弯路。

**执行流程**

它的流程最完整：

1. 捕获意图。
2. 判断是否属于 wrapper skill。
3. 做 prior art research。
4. 访谈用户并补足边界条件。
5. 写作 skill。
6. 创建测试用例。
7. 跑 with-skill / baseline eval。
8. 聚合 benchmark 和用户反馈。
9. 迭代改写。
10. 优化 description。
11. 确认编辑的是 source location，而不是缓存目录。
12. 做 sanitization review。
13. 做 security review。
14. package。
15. 更新 marketplace。
16. ship 或继续迭代。

**设计深度**

它覆盖范围最深、最广：用户沟通 UX、AskUserQuestion、wrapper skill、prior art 八渠道、inline vs fork、skill composition、pipeline handoff、自动探测、测试、脱敏、安全、打包、marketplace。

代价是主文件很长，运行时认知负担高。它是一套完整 production workflow，而不是轻量 authoring guide。

**设计巧思**

- “先手动解决问题，不要上来就建 skill”：没有亲自失败过，就写不出能防止失败的 skill。
- 把失败记录视为 skill 的独特价值，尤其是 `Do NOT attempt` 类内容。
- inline vs fork 决策表非常关键，因为 subagent 不能再 spawn subagent，错误选择会让 skill 静默失效。
- 自动探测能力优于让用户传 flags：skill 应该发现自己能做什么，再向用户解释。
- pipeline handoff 把多个 skill 设计成可组合工作流，但必须让用户 opt-in。
- sanitization 强调人工通读才是真正 gate，grep 和 scanner 只是辅助。

### getsentry `skill-writer`

**设计哲学**

getsentry 的 `skill-writer` 以“最大化高价值输入覆盖，最小化运行 token 浪费”为成功条件。它强烈反对把所有知识塞进主文件，而是把 `SKILL.md` 设计成 runtime router。

它的核心不是一个线性模板，而是先判断当前任务属于 create、update、synthesize、iterate 哪种路径，再加载对应 reference。

**执行流程**

主流程为：

1. 解析目标、路径和 skill 形态。
2. 选择最低必要 workflow path。
3. 必要时执行 source-backed synthesis。
4. 如果来自正反例或结果反馈，先走 iteration path。
5. author 或 update artifacts。
6. 优化 description。
7. 注册并验证。

**设计深度**

虽然本次下载到的只有主文件，没有它列出的全部 references，但从结构可以看出它的架构意识很强：

- mode selection。
- execution shape。
- source discovery。
- source adaptation。
- reference architecture。
- output contracts。
- registration validation。
- workflow mechanics。
- provider-specific constraints。

它的重点是把复杂工作拆成可路由的 leaf references，避免一次加载过量上下文。

**设计巧思**

- 每个 reference 都有明确的 “Open when you need to...” 条件。
- 默认选择最简单足够的 execution shape；若选择复杂方案，需要记录为什么简单方案不够。
- authoring 前要求 precision check：新增指导前先判断是否应该收窄、替换或删除已有内容。
- 使用 provider-specific mechanics 前必须记录 portability implications。

### getsentry `skill-scanner`

**设计哲学**

`skill-scanner` 不是生成器，而是高质量 meta-skill 生态必备的审计器。它把 skill 当成供应链对象：skill 可能携带提示注入、恶意脚本、过度权限、秘密泄露和持久化配置污染。

它的核心观点是：pattern matching 只能给出线索，最终要判断意图。

**执行流程**

审计流程为：

1. 发现扫描目标。
2. 运行自动静态扫描。
3. 校验 frontmatter。
4. 分析 prompt injection。
5. 做行为分析。
6. 审查 scripts。
7. 做 supply-chain assessment。
8. 做 permission analysis。
9. 输出 findings、confidence、risk level 和 remediation。

**设计深度**

安全维度很深，尤其关注普通 skill author 容易忽略的攻击面：

- 描述与实际指令不一致。
- 修改 agent 全局配置或 memory。
- symlink 指向 skill 外部。
- frontmatter hooks 自动执行。
- 命令替换在加载期运行。
- test files 被测试框架自动发现执行。
- npm lifecycle hooks。
- 图片 metadata 中的隐藏指令。

**设计巧思**

- 区分“讨论注入模式”和“执行注入攻击”，避免误伤安全教学类 skill。
- 用 HIGH / MEDIUM / LOW confidence 防止把不确定风险包装成确定漏洞。
- 权限分析不只看工具列表，还要看 skill body 是否实际需要这些工具。
- 输出格式天然适合进入后续修复流程。

## 全局设计共性范式

### 1. Description 是一级接口

所有高质量 meta-skill 都把 `description` 当作触发接口。agent 在加载 body 前只能看到 name 和 description，所以“何时使用”必须写在 description 中，而不是写在 body 的 “When to use” 章节里。

一个好的 description 通常包含：

- 能力概述。
- “Use when...” 或同等触发短语。
- 用户真实会说的关键词、近义词、缩写、问题词。
- should-trigger 与 should-not-trigger 的边界意识。

### 2. `SKILL.md` 是路由器，不是资料仓库

成熟设计都避免把 `SKILL.md` 写成百科全书。主文件应该保留：

- 核心工作流。
- 关键决策点。
- 常见错误。
- reference 路由。
- scripts/assets 使用入口。

详细模式、长例子、schema、平台细节、调研方法应放进 references。确定性、重复性、脆弱的动作应放进 scripts。

### 3. 先提炼经验，再写结构

真正有价值的 skill 不是“把网上最佳实践改写一遍”，而是沉淀：

- 用户已经验证过的流程。
- 调试中发现的失败路径。
- 某类任务的隐性判断标准。
- 成功输出长什么样。
- 哪些方案不要再试。

这对本项目尤其重要，因为目标是“凝聚我自己经验的高质量 meta-skill”。公共 meta-skill 只能提供结构和方法，真正的差异化来自个人经验。

### 4. 按风险决定自由度

共同范式是让 skill 的约束强度匹配任务脆弱性：

| 任务类型 | 合适形态 |
| --- | --- |
| 多种方案都可行、依赖判断 | 原则、启发式、示例 |
| 有偏好模式但需少量适应 | 模板、伪代码、checklist |
| 容易出错且需要稳定复现 | 脚本、schema、validator |

这避免两个极端：对开放任务过度约束，或对脆弱任务只给泛泛建议。

### 5. 用真实 eval 防止自嗨

结构正确不代表 skill 有用。高质量 meta-skill 通常需要至少三层验证：

1. 结构验证：frontmatter、命名、引用、文件组织。
2. 行为验证：真实 prompts 是否能产出更好结果。
3. 触发验证：description 是否在正确场景触发、在近似场景不误触发。

Anthropic/daymade 的 with-skill vs baseline 是最强范式。OpenAI/oakoss 的 quick validation 是最低门槛。

### 6. 从反馈中抽象，不要过拟合

eval 的目的不是让 skill 只通过那几个例子，而是用例子暴露可泛化的问题。好的迭代会问：

- 失败是否来自缺少流程？
- 是否缺少可复用脚本？
- 是否 reference 路由不清？
- 是否 description 触发过宽或过窄？
- 是否 skill 让 agent 做了无效探索？

差的迭代会给每个测试样例加特判。

### 7. 安全、脱敏、来源是发布 gate

公开或共享 skill 必须处理：

- 凭据和 token。
- 真实路径、用户名、邮箱。
- 公司、项目、客户、人员名称。
- 真实业务数据或会议片段。
- 隐性内部术语。
- 第三方许可证。
- 脚本供应链和运行权限。

scanner 只能发现已知模式。真正的脱敏 gate 是人工通读每个具体名词、例子和片段，判断它是否像从真实项目中拿出来的。

### 8. 可移植性与平台能力要显式取舍

不同 meta-skill 对平台特性的态度不同：

- oakoss 偏 open standard。
- OpenAI 偏 Codex 和 `agents/openai.yaml`。
- Anthropic/daymade 偏 Claude Code、subagent、viewer、AskUserQuestion。
- getsentry 同时关注 provider-specific references 和 portability implications。

一个成熟的个人 meta-skill 应该显式说明：哪些规则是通用的，哪些规则只适用于 Codex/Claude Code/特定插件系统。

## 关键约束清单

### 结构约束

- `SKILL.md` 是唯一必需文件。
- `name` 应短、稳定、kebab-case，并与目录名匹配。
- `description` 必须包含能力和触发场景。
- `references/` 用于长知识、schema、模式、示例、背景资料。
- `scripts/` 用于确定性、重复性、脆弱操作。
- `assets/` 用于模板、图片、静态资源。
- 不要新增不服务运行时的文档。

### 内容约束

- 写 agent 不知道但稳定需要知道的东西。
- 用命令式、可执行的语言。
- 给出正例、反例、常见错误和失败路径。
- 把“为什么”写清楚，减少机械的强制句。
- 不要把个人经验稀释成网上常见空话。
- 明确不能做什么、不要尝试什么。

### 触发约束

- 所有触发信息必须在 frontmatter description 中。
- description 需要覆盖用户真实表达，包括口语、缩写、近义词、问题词。
- 要设计 near-miss negative cases，避免误触发。
- 不要让 description 过于宽泛，抢走其他 skill 的场景。

### 评测约束

- 测试 prompts 应该像真实用户会说的话，而不是抽象标签。
- 客观任务可以加 assertions；主观任务应偏人工 review。
- 新 skill 的 baseline 是 without-skill；改旧 skill 的 baseline 可以是旧版本。
- 指标至少关注输出正确性、token、时间、工具调用、错误数。
- 迭代时保留 working examples 和 holdout examples。

### 安全与发布约束

- 公开前必须做人工脱敏通读。
- 脚本必须说明依赖、错误处理和权限边界。
- 不要修改 agent 全局配置、memory、hooks，除非 skill 明确就是做这件事且用户授权。
- 检查 symlink、hooks、生命周期脚本、测试自动执行等隐性攻击面。
- 保存来源和许可证说明。

## 对 `skill-smith` 的启发

`skill-smith` 不应该只是另一个 `skill-creator` 模板。更合理的定位是：帮助用户把“自己已经付过代价获得的经验”锻造成可复用 skill。

建议后续设计吸收以下组合：

| 维度 | 吸收对象 | 落到 `skill-smith` 的方式 |
| --- | --- | --- |
| 评测闭环 | Anthropic | 内置 create -> eval -> feedback -> iterate 的主循环 |
| 上下文经济 | OpenAI | 让 `SKILL.md` 保持高密度，references 按需加载 |
| 标准约束 | oakoss | 提供结构、命名、frontmatter、reference 规范 |
| 经验萃取 | daymade | 强调手动解决、失败记录、prior art、wrapper skill |
| 路由架构 | getsentry skill-writer | 用 “open when...” 管理 reference |
| 安全 gate | getsentry skill-scanner | 把脱敏、权限、供应链扫描纳入发布前检查 |

一个有个人风格的 meta-skill 应该特别强化三件事：

1. **经验采矿**：从对话、项目、失败记录、手动执行过程里提炼可复用判断。
2. **反失败知识**：系统记录 `Do NOT attempt`、已验证失败原因、危险近路。
3. **质量门槛**：不把“写完 SKILL.md”当完成，而以真实任务表现、触发准确性、安全性作为完成标准。

