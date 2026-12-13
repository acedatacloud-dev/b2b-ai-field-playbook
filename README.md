# B2B AI Field Playbook｜企业 AI 商业化与一线落地工作台

> **来自真实 B2B AI 客户、伙伴与企业落地现场的开源判断系统。**  
> A field-driven playbook, template kit, and Agent Skill library for B2B AI founders, FDEs (Forward Deployed Engineers), enterprise sales/solutions teams, and internal AI champions.

---

## 为什么做这个仓库？

在企业 AI 现场，最难的往往不是“模型够不够强”，而是：

- 客户说“我们有 AI 需求”，但它究竟是兴趣、真实需求，还是合格商机？
- 买单者、使用者、推动者和担责者不是同一个人，项目为什么做到一半卡住？
- POC 怎么避免滑成无边界的免费定制？交付边界和退出条件怎么写？
- 一次项目做完后，怎么把现场经验沉淀成产品、模板、Skill 和可复用的商业复利？

这个仓库不是泛 AI 资讯合集，也不是销售话术库，而是我（**LUCKYLEE**，公众号「是LUCKYLEE」）把自己在企业 AI 销售、伙伴生态与 FDE（Forward Deployed Engineer）一线沉淀下来的**文章框架、空白诊断模板与可安装 Agent Skills** 整理成的开源知识工作台。

> **开源与商业原则：尊重开源，拥抱商业化（Build in the open. Commercialize with integrity.）**  
> 公开层提供完整、可独立使用的判断框架、模板与 Agent Skills；如果你正卡在某个具体客户、商机或团队工作流里需要外部诊断与陪跑，请查看 [CONSULTING.md](CONSULTING.md)。

---

## 仓库全景地图

### 1. 核心方法论（4 大模块）

| 模块 | 解决的核心问题 | 当前收录（v0.1） |
| --- | --- | --- |
| **[01-demand-and-qualification/](01-demand-and-qualification/)** | **需求判断与商机取舍**：区分兴趣、真实需求与合格商机，识别一线现场错位 | • [“我们有 AI 需求”，其实还不算需求](01-demand-and-qualification/01-demand-signal-vs-qualified.md)<br>• [Field note｜企业 AI 现场里的错位](01-demand-and-qualification/02-field-note-enterprise-ai-mismatch.md) |
| **[02-poc-and-delivery-boundary/](02-poc-and-delivery-boundary/)** | **有限验证与交付边界**：标准能力如何完成现场定义，POC 如何避免变成免费定制 | • [AI 产品为什么必须在客户现场完成最后一次定义？](02-poc-and-delivery-boundary/01-standard-product-is-not-enough.md)<br>• [POC 不是免费试用](02-poc-and-delivery-boundary/02-poc-is-not-a-free-trial.md) |
| **[03-org-pricing-and-ecosystem/](03-org-pricing-and-ecosystem/)** | **定价、组织角色与生态**：FDE 价值定价、CIO 与 FDE 分工、组织命题 | • [FDE 到底值多少钱？这可能不只是一个工资问题](03-org-pricing-and-ecosystem/01-how-much-is-an-fde-worth.md)<br>• [企业内的 Agent 不是一个单纯的技术产品，而是一个组织命题](03-org-pricing-and-ecosystem/02-enterprise-agent-is-an-org-issue.md)<br>• [CIO 负责让 AI 进组织，FDE 负责让 AI 出结果](03-org-pricing-and-ecosystem/03-cio-and-fde.md) |
| **[04-ai-native-sales-and-leverage/](04-ai-native-sales-and-leverage/)** | **AI-native Sales 与能力复利**：蒸馏 Skill、工作流实战、CRM 与 Ontology | • [“蒸馏”了我们北美销售负责人的 Skill](04-ai-native-sales-and-leverage/01-distilling-sales-vp-skill.md)<br>• [从会议纪要到 Playbook，中间还差什么？](04-ai-native-sales-and-leverage/02-from-meeting-minutes-to-playbook.md)<br>• [探索 AI-native Sales 过程中的阶段性思考](04-ai-native-sales-and-leverage/03-ai-native-sales-reflections.md)<br>• [从用 AI 到卖 AI，我的销售工作到底变了多少？](04-ai-native-sales-and-leverage/04-from-using-ai-to-selling-ai.md) ⭐<br>• [用 AI 跑通销售工作流之后，我才看懂 CRM 和 Ontology 原来是一件事](04-ai-native-sales-and-leverage/05-crm-and-ontology.md) |

### 2. 一线现场与人物样本

- **[field-notes/](field-notes/)**：行业现场对照与一线会议观察
  - [走进充满褶皱的 AI 现场：读 Kimi 16 家企业观察与我的一线对照](field-notes/01-kimi-16-enterprises-field-notes.md)
  - [AI 公司的下一道坎不在模型：汉坤 AI 论坛的 36 条笔记](field-notes/02-hankun-ai-forum-36-notes.md)
- **[interviews/](interviews/)**：不同行业 FDE 一线实践者对谈（原载于《别处上岸》栏目）
  - [从中台支持到业务前台：一个快消 FDE 的一线观察](interviews/01-fmcg-fde-frontline.md)
  - [在日本市场做 FDE：AI 落地不是追新，而是走进客户现场](interviews/02-japan-fde-field-notes.md)
  - [从大模型销售到面包店 FDE，真正的 AI 落地，要先看懂一门生意](interviews/03-bakery-fde-business-sense.md)

### 3. 拿来即用的模板（`templates/`）

- **[一页需求沟通表](templates/one-page-demand-intake.md)**：把客户模糊的 AI 诉求还原成具体任务、证据缺口、责任人与最轻下一步。
- **[一页 POC 验证契约与启动画布](templates/poc-validation-contract.md)**：投入工程资源前，把决策问题、证据标准、双方投入与退出路径写在一页纸上。

### 4. 可安装的 Agent Skills（`skills/`）

可直接装进 Claude Code、Codex、Antigravity 等支持 `SKILL.md` 的 Agent 工具，或直接粘贴到对话中使用：

- **[`deal-qualification-review`](skills/deal-qualification-review/SKILL.md)**：输入一段客户会议纪要或商机背景，按“六道门”判断成熟度，输出缺失证据、风险点与最轻有效下一步。
- **[`poc-contract-generator`](skills/poc-contract-generator/SKILL.md)**：输入拟验证的 AI 场景与约束条件，自动生成《一页 POC 验证契约》与退出规则。
- **[`assess-agent-task-fit`](skills/assess-agent-task-fit/SKILL.md)**：在把具体业务任务交给 AI Agent 之前，按 7 个维度评估适用性、风险等级（S1–S4）与最小安全试点方案。

---

## 推荐阅读路径

- **如果你是 AI B2B 创业者 / FDE**：先看 `01-demand-signal-vs-qualified` → `02-poc-is-not-a-free-trial` → 直接套用 `templates/` 两张表。
- **如果你是企业销售 / 售前 / 解决方案**：先看 `04-from-using-ai-to-selling-ai` → `01-distilling-sales-vp-skill` → 安装 `skills/deal-qualification-review`。
- **如果你是企业内部 AI 推进者 / CIO / 业务负责人**：先看 `03-cio-and-fde` → `01-kimi-16-enterprises-field-notes` → 使用 `skills/assess-agent-task-fit`。

---

## 即将更新（v0.2 Roadmap）

- `01-demand-and-qualification/`：补齐《谁出钱、谁使用、谁承担结果？》与《这单还值得写方案吗？自己接还是做引荐？》互动算账课
- `02-poc-and-delivery-boundary/`：补齐《什么才算真实的商业进展？（含输单复盘）》《先写清楚如何停止，才有资格开始交付》
- `03-org-pricing-and-ecosystem/`：补齐《跟 AI 渠道伙伴聊合作，我想听他讲两单生意》《听到一家企业有上万个 Agent，我为什么反而有点害怕？》
- `04-ai-native-sales-and-leverage/`：补齐《AI 销售工作台实测与架构思考》《从碎石路到高速公路》
- `templates/`：新增《商机与输单交叉复盘清单》《接单 vs 引荐算账表》

---

## 关于作者与合作咨询

- **作者**：LUCKYLEE，长期在一线做企业 AI 商业化、客户与伙伴生态、FDE 场景共创与 AI-native Sales 工作流实践。
- **公众号**：搜索 **「是LUCKYLEE」**（延伸阅读：[《做销售之后，我更深刻地理解 PMF、分销、产品迭代与组织协同》](https://mp.weixin.qq.com/s/3XRaRSLWfFMOhRTmnjgNPg)）
- **1:1 商机诊断 / 企业落地与 AI-native Sales 咨询**：详见 [CONSULTING.md](CONSULTING.md)

---

## 许可协议与内容边界

- 本仓库中的**模板（`templates/`）与 Agent Skills（`skills/`）**采用 **MIT License**，欢迎个人与团队自由使用、修改和二创。
- 本仓库中的**原创文章与现场笔记**采用 **CC BY-NC-SA 4.0**，转载请注明出处与仓库链接。
- 所有一线案例均已做去标识化与通用机制抽象，不代表任何特定雇主或客户的官方立场。
