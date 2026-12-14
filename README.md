# B2B AI Field Playbook｜企业 AI 商业化与一线落地工作台

> 一份持续更新的开源一线手册：写给 B2B AI 创业者、FDE、企业销售/售前、数据与后训练从业者，以及企业内部 AI 推进者。  
> A living, field-driven playbook, template kit, and Agent Skill library built from real enterprise AI sales, partner ecosystems, and deployment trenches.

---

## 这个仓库写什么？

做企业 AI 商业化和一线落地越久，越觉得决定输赢的往往不是“谁的 Demo 更炫”，而是几个很朴素、但绕不开的 To B 硬问题：

1. **避不过的信任基础**：谁原本就跟目标客户有信任基础，谁更理解信任是怎么建起来的，且真的能把模糊需求转成企业客户价值？
2. **关系深度决定交付深度**：如果只是浅层甲乙方关系，客户敢让你碰、你能交付的东西其实非常有限；只有走向更深的利益绑定（长期共担、联合生态、交叉持股甚至并购或内化），企业才愿意把核心业务资产交给外部团队做深度改造。
3. **怎么团结可以团结的人**：从通用模型到专家数据/后训练，再到老客信任渠道与现场 FDE，怎么把不同基因的玩家拼成围绕一个客户价值的完整交付生态？

这也是我做这个开源仓库的三个目的：**① 系统梳理自己的知识与认知迭代；② 作为长期公开打磨的个人品牌作品；③ 给正在一线卡壳的朋友提供可直接拿去用的模板与 Agent Skills**（需要针对真实商机、生态合作或工作流做 1:1 诊断与陪跑，见 [CONSULTING.md](CONSULTING.md)）。

👉 **先读总论**：[00｜回到 To B 的底层：信任基础、利益绑定，与为什么白手起家越来越难](00-thesis-trust-and-alignment.md)

![企业 AI 落地的底层真相：关系深度决定交付深度](assets/00-thesis/trust-depth-matrix.jpg)

```mermaid
flowchart LR
    G0["Gate 0<br/>信任深度 × 资产敏感度"] --> M1["01 需求判断<br/>六道门筛掉伪需求"]
    M1 --> M2["02 有限验证<br/>POC 契约守住止损线"]
    M2 --> M3["03 深水区生态<br/>数据 · 后训练 · 团结伙伴"]
    M3 --> M4["04 组织与定价<br/>CIO 治理 × FDE 出结果"]
    M4 --> M5["05 能力复利<br/>Skill · Playbook · Ontology"]
    M5 -. "沉淀信任资产" .-> G0
```

---

## 完整蓝图目录（`✅ 已上线` / `📝 计划更新`）

> 这份仓库按“持续共建（Build in Public）”的方式推进：先把完整蓝图和已经打磨好的核心内容放上来，标有 `📝 计划更新` 的章节会按周陆续补齐。

### 00｜总论与新人起步
- ✅ [00｜总论：回到 To B 的底层——信任基础、利益绑定，与为什么白手起家越来越难](00-thesis-trust-and-alignment.md)
- ✅ [小白知识库｜20 个新人应知应会的核心名词（Glossary）](glossary/beginner-knowledge-base.md)
- ✅ [行业玩家与生态位图谱｜基因、切入点与生态作用](landscape/ecosystem-players.md)（含待补玩家清单，欢迎 PR 自荐）

### 01｜需求判断与信任起步（`01-demand-and-qualification/`）
- ✅ [01｜“我们有 AI 需求”，其实还不算需求（含 Gate 0 信任深度与六道门）](01-demand-and-qualification/01-demand-signal-vs-qualified.md)
- ✅ [02｜Field note｜企业 AI 现场里的错位](01-demand-and-qualification/02-field-note-enterprise-ai-mismatch.md)
- 📝 `03｜谁出钱、谁使用、谁承担结果？画清项目的真实组织地图`
- 📝 `04｜这单还值得写方案吗？自己接项目还是做引荐？（含实操算账练习）`

### 02｜有限验证与交付边界（`02-poc-and-delivery-boundary/`）
- ✅ [01｜AI 产品为什么必须在客户现场完成最后一次定义？](02-poc-and-delivery-boundary/01-standard-product-is-not-enough.md)
- ✅ [02｜POC 不是免费试用（含 4 类不确定性与一页验证契约）](02-poc-and-delivery-boundary/02-poc-is-not-a-free-trial.md)
- 📝 `03｜什么才算真实的商业进展？（Milestone vs. Natural Outcome 与输单交叉取证）`
- 📝 `04｜先写清楚如何停止，才有资格开始交付（最小 SOW 与生产治理七道门）`

### 03｜数据、后训练与完整交付生态（`03-data-post-training-and-ecosystem/`）
- ✅ [00｜总览：识别需求 → 推进合作 → 团结可团结的人 → 构建完整交付生态](03-data-post-training-and-ecosystem/00-overview-data-post-training-ecosystem.md)
- ✅ [01｜合适的律师，为什么不愿意参与专家数据](03-data-post-training-and-ecosystem/01-why-right-lawyers-skip-expert-data.md)
- ✅ [02｜跟 AI 渠道伙伴聊合作，我想听他讲两单生意](03-data-post-training-and-ecosystem/02-channel-partners-two-deals.md)
- 📝 `03｜从浅层交易到深度利益绑定：围绕一个客户价值构建 Whole Product 交付生态`
- 📝 `04｜开源让客户先认识你，却不会替客户完成采购`

### 04｜组织角色与商业定价（`04-org-and-pricing/`）
- ✅ [01｜FDE 到底值多少钱？这可能不只是一个工资问题](04-org-and-pricing/01-how-much-is-an-fde-worth.md)
- ✅ [02｜企业内的 Agent 不是一个单纯的技术产品，而是一个组织命题](04-org-and-pricing/02-enterprise-agent-is-an-org-issue.md)
- ✅ [03｜CIO 负责让 AI 进组织，FDE 负责让 AI 出结果](04-org-and-pricing/03-cio-and-fde.md)
- 📝 `04｜听到一家企业有上万个 Agent，我为什么反而有点害怕？（微创新与生产化断层）`

### 05｜AI-native Sales 与能力复利（`05-ai-native-sales-and-leverage/`）
- ✅ [00｜模块导览](05-ai-native-sales-and-leverage/README.md)
- ✅ [01｜“蒸馏”了我们北美销售负责人的 Skill](05-ai-native-sales-and-leverage/01-distilling-sales-vp-skill.md)
- ✅ [02｜从会议纪要到 Playbook，中间还差什么？](05-ai-native-sales-and-leverage/02-from-meeting-minutes-to-playbook.md)
- ✅ [03｜探索 AI-native Sales 过程中的阶段性思考](05-ai-native-sales-and-leverage/03-ai-native-sales-reflections.md)
- ✅ [04｜从用 AI 到卖 AI，我的销售工作到底变了多少？](05-ai-native-sales-and-leverage/04-from-using-ai-to-selling-ai.md) ⭐
- ✅ [05｜用 AI 跑通销售工作流之后，我才看懂 CRM 和 Ontology 原来是一件事](05-ai-native-sales-and-leverage/05-crm-and-ontology.md)
- 📝 `06｜AI 销售工作台实测与架构思考（Codex / Antigravity / 团队协作）`
- 📝 `07｜从碎石路到高速公路：一次次现场经验怎么沉淀成长期复利`

### 06｜一线现场与 FDE 人物样本（`field-notes/` & `interviews/`）
- ✅ [现场对照｜走进充满褶皱的 AI 现场：读 Kimi 16 家企业观察与我的一线对照](field-notes/01-kimi-16-enterprises-field-notes.md)
- ✅ [行业笔记｜AI 公司的下一道坎不在模型：汉坤 AI 论坛的 36 条笔记](field-notes/02-hankun-ai-forum-36-notes.md)
- 📝 `专题｜制造业 AI 落地为什么慢？（含责任系统、AI 大赛、70 分原型到生产级等 6 篇）`
- ✅ [FDE 访谈 01｜从中台支持到业务前台：一个快消 FDE 的一线观察](interviews/01-fmcg-fde-frontline.md)
- ✅ [FDE 访谈 02｜在日本市场做 FDE：AI 落地不是追新，而是走进客户现场](interviews/02-japan-fde-field-notes.md)
- ✅ [FDE 访谈 03｜从大模型销售到面包店 FDE，真正的 AI 落地，要先看懂一门生意](interviews/03-bakery-fde-business-sense.md)

### 07｜空白模板与可安装 Agent Skills（`templates/` & `skills/`）
- ✅ [模板｜一页需求沟通表（含 Gate 0 信任深度与六道门快检）](templates/one-page-demand-intake.md)
- ✅ [模板｜一页 POC 验证契约与启动画布](templates/poc-validation-contract.md)
- 📝 `模板｜商机进展与输单交叉复盘清单`
- 📝 `模板｜自己接单 vs. 做引荐 算账与边界表`
- ✅ [Skill｜`deal-qualification-review`（客户纪要 → Gate 0 + 六道门判断与下一步）](skills/deal-qualification-review/SKILL.md)
- ✅ [Skill｜`poc-contract-generator`（拟验证场景 → 一页 POC 验证契约）](skills/poc-contract-generator/SKILL.md)
- ✅ [Skill｜`assess-agent-task-fit`（企业业务任务 AI 适用性与 S1–S4 风险评估）](skills/assess-agent-task-fit/SKILL.md)

---

## 推荐阅读顺序

- **刚入行 / 跨界新人**：先看 [小白知识库](glossary/beginner-knowledge-base.md) → [行业玩家图谱](landscape/ecosystem-players.md) → [00-总论](00-thesis-trust-and-alignment.md)。
- **AI B2B 创业者 / 商业化负责人**：[00-总论](00-thesis-trust-and-alignment.md) → [模块 03：数据、后训练与交付生态](03-data-post-training-and-ecosystem/00-overview-data-post-training-ecosystem.md) → [POC 不是免费试用](02-poc-and-delivery-boundary/02-poc-is-not-a-free-trial.md)。
- **一线销售 / 售前 / FDE**：[“我们有 AI 需求”，其实还不算需求](01-demand-and-qualification/01-demand-signal-vs-qualified.md) → [从用 AI 到卖 AI](05-ai-native-sales-and-leverage/04-from-using-ai-to-selling-ai.md) → 直接拿 `templates/` 和 `skills/` 去用。

---

## 关于作者与合作咨询

- **作者**：LUCKYLEE，长期在一线做企业 AI 商业化、客户与伙伴生态、数据/后训练合作探索与 AI-native Sales 实践。
- **公众号**：搜索 **「是LUCKYLEE」**（延伸阅读：[《做销售之后，我更深刻地理解 PMF、分销、产品迭代与组织协同》](https://mp.weixin.qq.com/s/3XRaRSLWfFMOhRTmnjgNPg)）
- **1:1 商机诊断 / 生态合作梳理 / 工作台陪跑**：详见 [CONSULTING.md](CONSULTING.md)
- **许可协议**：`templates/` 与 `skills/` 采用 MIT License；原创文章与笔记采用 CC BY-NC-SA 4.0（详见 [LICENSE](LICENSE)）。
