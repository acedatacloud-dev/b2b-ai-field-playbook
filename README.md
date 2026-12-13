# B2B AI Field Playbook｜企业 AI 商业化、交付生态与一线落地工作台

> **回到 To B 的底层：信任基础、利益共享，与围绕真实客户价值的完整交付生态。**  
> A field-driven playbook, template kit, and Agent Skill library for B2B AI founders, FDEs (Forward Deployed Engineers), enterprise sales/solutions teams, data/post-training builders, and internal AI champions.

---

## 核心总论（2026 年底认知底座）

模型与 Agent 框架正在快速拉平技术门槛。走进真实企业现场越久，越会发现决定输赢的不是“谁的 Demo 更炫”，而是两个最古老的 To B 硬约束：

1. **避不过的信任基础**：谁原本就握有目标客户的信任，谁对“信任”有更深的理解，且能把模糊需求转化为实际的企业客户价值？
2. **决定交付深度的利益共享**：浅层甲乙方关系下，客户只敢交出外围效率场景；只有进入更深的利益绑定（长期共担、联合生态、交叉持股、并购或内部 FDE 化），企业才愿意把核心业务资产交给外部团队做深度改造。

当市场玩家激增，大部分既缺少信任基础、又无法建立深度利益绑定的白手起家玩家，很难单靠技术获得可持续竞争优势。因此，这套 Playbook 关注的不只是“怎么卖产品”或“怎么签 POC”，更关注**如何在真实信任水位下做判断、守边界、做数据与后训练合作、团结可以团结的人，并围绕客户价值构建完整交付生态**。

👉 **必读开篇**：[00｜总论：回到 To B 的底层——信任基础、利益绑定，与为什么白手起家越来越难](00-thesis-trust-and-alignment.md)

> **开源与商业原则：尊重开源，拥抱商业化（Build in the open. Commercialize with integrity.）**  
> 公开层提供完整、可独立使用的判断框架、模板与 Agent Skills；如果你正卡在某个真实客户、商机、生态合作或团队工作流里需要外部诊断与陪跑，请查看 [CONSULTING.md](CONSULTING.md)。

---

## 仓库全景地图（5 大模块 + 玩家图谱 + 小白知识库 + 工具与 Skills）

### 1. 核心方法论（5 大模块）

| 模块 | 解决的核心问题 | 当前收录 |
| --- | --- | --- |
| **[00-总论](00-thesis-trust-and-alignment.md)** | **底层世界观**：信任基础 × 利益绑定深度，为什么白手起家越来越难 | • [回到 To B 的底层：信任基础、利益绑定与竞争真相](00-thesis-trust-and-alignment.md) |
| **[01-demand-and-qualification/](01-demand-and-qualification/)** | **需求判断与信任起步**：区分兴趣、真实需求与合格商机，识别一线现场错位 | • [“我们有 AI 需求”，其实还不算需求](01-demand-and-qualification/01-demand-signal-vs-qualified.md)<br>• [Field note｜企业 AI 现场里的错位](01-demand-and-qualification/02-field-note-enterprise-ai-mismatch.md) |
| **[02-poc-and-delivery-boundary/](02-poc-and-delivery-boundary/)** | **有限验证与交付边界**：标准能力如何完成现场定义，浅层关系下如何用 POC 契约止损 | • [AI 产品为什么必须在客户现场完成最后一次定义？](02-poc-and-delivery-boundary/01-standard-product-is-not-enough.md)<br>• [POC 不是免费试用](02-poc-and-delivery-boundary/02-poc-is-not-a-free-trial.md) |
| **[03-data-post-training-and-ecosystem/](03-data-post-training-and-ecosystem/)** | **数据、后训练与完整交付生态**：识别真实数据/后训练需求、推进合作、团结专家与伙伴、构建 Whole Product 生态 | • [数据、后训练与完整交付生态｜总览框架](03-data-post-training-and-ecosystem/00-overview-data-post-training-ecosystem.md) 🔥<br>• [合适的律师，为什么不愿意参与专家数据](03-data-post-training-and-ecosystem/01-why-right-lawyers-skip-expert-data.md)<br>• [跟 AI 渠道伙伴聊合作，我想听他讲两单生意](03-data-post-training-and-ecosystem/02-channel-partners-two-deals.md) |
| **[04-org-and-pricing/](04-org-and-pricing/)** | **组织角色与商业定价**：FDE 价值定价、CIO 与 FDE 分工、为什么企业 Agent 是组织命题 | • [FDE 到底值多少钱？这可能不只是一个工资问题](04-org-and-pricing/01-how-much-is-an-fde-worth.md)<br>• [企业内的 Agent 不是一个单纯的技术产品，而是一个组织命题](04-org-and-pricing/02-enterprise-agent-is-an-org-issue.md)<br>• [CIO 负责让 AI 进组织，FDE 负责让 AI 出结果](04-org-and-pricing/03-cio-and-fde.md) |
| **[05-ai-native-sales-and-leverage/](05-ai-native-sales-and-leverage/)** | **AI-native Sales 与能力复利**：蒸馏 Skill、会议纪要到 Playbook、CRM 与 Ontology 实战 | • [“蒸馏”了我们北美销售负责人的 Skill](05-ai-native-sales-and-leverage/01-distilling-sales-vp-skill.md)<br>• [从会议纪要到 Playbook，中间还差什么？](05-ai-native-sales-and-leverage/02-from-meeting-minutes-to-playbook.md)<br>• [探索 AI-native Sales 过程中的阶段性思考](05-ai-native-sales-and-leverage/03-ai-native-sales-reflections.md)<br>• [从用 AI 到卖 AI，我的销售工作到底变了多少？](05-ai-native-sales-and-leverage/04-from-using-ai-to-selling-ai.md) ⭐<br>• [用 AI 跑通销售工作流之后，我才看懂 CRM 和 Ontology 原来是一件事](05-ai-native-sales-and-leverage/05-crm-and-ontology.md) |

### 2. 行业玩家图谱与小白知识库（新人 & 生态共建入口）

- **[landscape/ecosystem-players.md](landscape/ecosystem-players.md)（行业玩家与生态位图谱）**：按 5 层生态位（模型与算力底座 → Agent 编排与协作空间 → 专家数据/评测与后训练 → FDE 交付与信任渠道 → AI-native Sales 工作台）梳理公开代表玩家，**欢迎行业玩家通过 PR/Issue 自荐曝光与共建**。
- **[glossary/beginner-knowledge-base.md](glossary/beginner-knowledge-base.md)（小白知识库｜20 个新人应知应会核心名词）**：用“一句话人话 + 一线避坑 + 延伸阅读”讲透 FDE、POC/Pilot、Eval/Rubric、Post-Training、Ontology、Skill、MCP、Harness、Whole Product 等高频术语。

### 3. 一线现场与人物样本

- **[field-notes/](field-notes/)**：
  - [走进充满褶皱的 AI 现场：读 Kimi 16 家企业观察与我的一线对照](field-notes/01-kimi-16-enterprises-field-notes.md)
  - [AI 公司的下一道坎不在模型：汉坤 AI 论坛的 36 条笔记](field-notes/02-hankun-ai-forum-36-notes.md)
- **[interviews/](interviews/)**（原载于《别处上岸》栏目）：
  - [从中台支持到业务前台：一个快消 FDE 的一线观察](interviews/01-fmcg-fde-frontline.md)
  - [在日本市场做 FDE：AI 落地不是追新，而是走进客户现场](interviews/02-japan-fde-field-notes.md)
  - [从大模型销售到面包店 FDE，真正的 AI 落地，要先看懂一门生意](interviews/03-bakery-fde-business-sense.md)

### 4. 拿来即用的模板（`templates/`）

- **[一页需求沟通表](templates/one-page-demand-intake.md)**：先检核“信任深度 × 资产敏感度”（Gate 0），再把客户模糊诉求还原成具体任务、证据缺口、责任人与最轻下一步。
- **[一页 POC 验证契约与启动画布](templates/poc-validation-contract.md)**：投入工程资源前，把决策问题、证据标准、双方投入与退出路径写在一页纸上。

### 5. 可安装的 Agent Skills（`skills/`）

可直接装进 Claude Code、Codex、Antigravity 等支持 `SKILL.md` 的 Agent 工具，或直接粘贴到对话中使用：

- **[`deal-qualification-review`](skills/deal-qualification-review/SKILL.md)**：输入客户会议纪要或商机背景，按“Gate 0 信任深度 + 六道门”判断成熟度，输出角色缺口、必问问题与最轻下一步。
- **[`poc-contract-generator`](skills/poc-contract-generator/SKILL.md)**：输入拟验证的 AI 场景与约束条件，自动生成《一页 POC 验证契约》与退出规则。
- **[`assess-agent-task-fit`](skills/assess-agent-task-fit/SKILL.md)**：在把具体业务任务交给 AI Agent 之前，按 7 个维度评估适用性、风险等级（S1–S4）与最小安全试点方案。

---

## 推荐阅读路径

- **如果你是刚入行的新人 / 跨界转型者**：先看 [小白知识库（20 个核心名词）](glossary/beginner-knowledge-base.md) → [行业玩家与生态位图谱](landscape/ecosystem-players.md) → [00-总论](00-thesis-trust-and-alignment.md)。
- **如果你是 AI B2B 创业者 / 商业化负责人**：先看 `00-总论` → `03-数据、后训练与完整交付生态` → `02-POC 不是免费试用`。
- **如果你是企业销售 / 售前 / FDE**：先看 `01-需求判断` → `05-从用 AI 到卖 AI` → 安装 `skills/deal-qualification-review`。
- **如果你在做数据/后训练/生态合作**：直接读 `03-data-post-training-and-ecosystem/` 整组文章。
- **如果你是企业内部 AI 推进者 / CIO**：先看 `04-CIO 与 FDE` → `field-notes/01-kimi-16-enterprises` → 使用 `skills/assess-agent-task-fit`。

---

## 关于作者与合作咨询

- **作者**：LUCKYLEE，长期在一线做企业 AI 商业化、客户与伙伴生态、数据/后训练合作探索、FDE 场景共创与 AI-native Sales 工作流实践。
- **公众号**：搜索 **「是LUCKYLEE」**（延伸阅读：[《做销售之后，我更深刻地理解 PMF、分销、产品迭代与组织协同》](https://mp.weixin.qq.com/s/3XRaRSLWfFMOhRTmnjgNPg)）
- **1:1 商机诊断 / 生态合作梳理 / AI-native Sales 工作台陪跑**：详见 [CONSULTING.md](CONSULTING.md)

---

## 许可协议与内容边界

- 本仓库中的**模板（`templates/`）与 Agent Skills（`skills/`）**采用 **MIT License**，欢迎个人与团队自由使用、修改和二创。
- 本仓库中的**原创文章与现场笔记**采用 **CC BY-NC-SA 4.0**，转载请注明出处与仓库链接。
- 所有一线案例均已做去标识化与通用机制抽象，不代表任何特定雇主或客户的官方立场。
