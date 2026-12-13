---
title: "合适的律师，为什么不愿意参与专家数据"
date: 2026-11-26
module: 03-data-post-training-and-ecosystem
status: published-refined-2026-12
---

# 合适的律师，为什么不愿意参与专家数据

> **Playbook 导读**：这篇写于 2026 年 11 月，回答的是[模块 03 总览](00-overview-data-post-training-ecosystem.md)里的第三个核心问题——**在数据与后训练合作中，怎么团结真正懂行的行业专家？**  
> 头部律所合伙人拒绝数据公司的理由只有七个字：**「找不到共同利益点」**。这也直接印证了本仓库的[总论](../00-thesis-trust-and-alignment.md)：浅层按小时买单的机制，拿不到最稀缺的核心专业资产。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/5CRHMjYMTF0oZRuIeQ4rBSiah7aKEZlT3wXDXNhpKVibvPOPVOEiaLdibLObSLqbUicgASZh573suQAPbAjWYLh32ibsLoxd7Cc7Eicia7O6YZx9u6s/640?wx_fmt=png&from=appmsg)

最近看到很多企业在招法律专家，让他们写数据、做评测。Mercor 的法律专家岗位挂牌 100 到 150 美元一小时，要求有法学学位，并持有有效执业执照。[1][2] Surge AI 把 Constitutional Lawyer 的门槛写得更高，岗位卡片上是 “Supreme Court, DOJ, or top firm Partner”，但没有标价格。[3]

国内这边，除了通用数据平台，大厂和法律 AI 团队也都在下场。TalentsAI 官网首页的「法律与合规」卡片挂牌 300 到 600 元一小时，点进具体出题岗接口，写的却是按量付费 200 到 300 元一项，最终以培训文档为准。[4][29] Bencher AI 的法律评测岗挂牌 100 到 300 元一小时。[5] 阿里晓天睿士的法律招募文案写，报酬是 100 到 10000 元一题，按项目实际情况结算。[6] 腾讯混元智囊团把法律职业资格或 BAR 写进门槛，首页不写数字，报名前可见计价。[7] 最近像案牍、幂律这类法律 AI 公司也在招外部律师专家，开出 1 万到 5 万元一个月的项目制合作。[30][31]

前段时间，我跟一位在头部律所做争议解决的合伙人朋友聊过合作的可能性。在我看来，他属于非常合适的人选，成长于最头部的律所、最专业的业务领域、擅长使用各类AI工具，甚至还有自己专门用来评估各项工具的一套bench。果不其然，已经有不少做数据的公司找过他，但他都拒掉了，理由很简单：「找不到共同利益点」。他泼了不少冷水，倒正好让我看清，已经跑通自己业务的律师是怎么算这笔账的。

顺着他的想法，我又去翻了不少海外的公开帖和报道，看到了完全相反的另一群人。美国一位自己开所的律师 Sara Kubik 就在业务淡季接这种兼职，还写训练工作 “has made me a better lawyer”。[8][9]

同样是挂在招募页上的「法律专家」，有人在认真接单，有人看都不看一眼。差别其实不在律师对 AI 感不感兴趣，也不只是报价高低，而是这几拨人背后的生意结构和时间账本来就不是一回事。

注：文中提到的报酬均为各家公开挂牌价，不代表实际到手收入，本次也未登录各平台任务后台。

## 01 | 如何定义「法律专家」

今天各家数据厂商和法律 AI 团队怎么定义专家、用什么维度筛选，并没有一把统一的尺子。执照、学历、年限、法域、前任经历、面试，每家拣自己的几项，再配上各自的度量办法。

公司 / 项目

主要维度

定义或筛选原文

引用

Mercor / Legal Expert

法学学位、执业执照、AI 面试

“A J.D., LL.B., or LL.M. and a current license to practice”. “The firm name matters less than whether you did the drafting and the analysis yourself”. 申请含 AI 面试

[1][2][10]

Surge AI / Constitutional Lawyer

前任经历（最高法院助理、上诉律师、顶级所等）

“Current or former Supreme Court clerk, appellate advocate, or senior counsel at a top law firm, government office, or legal nonprofit (required)”。岗位卡片：“Supreme Court, DOJ, or top firm Partner”

[3]

Outlier（Scale AI） / 新加坡法律专家

法学学位、执业经验、技能测评

“A Juris Doctorate (J.D.) or an equivalent degree in Law or Legal Studies.” “Experience working as a practicing lawyer or attorney.” 申请含 skill evaluation

[11]

Snorkel AI / Law Expert Community

法学学位和/或实务经验

“We look for JDs and legal professionals with a graduate law degree and/or proven work experience in law or legal practice.”

[12]

Handshake AI Fellowship / （非法律岗，对照）

学历（硕士、博士、博士后）

“Most roles require graduate-level expertise (Master’s, PhD, or Postdoc).”

[13]

micro1 / 费率指南（对照）

面试表现，不看简历表述

“The interview assesses what you can do, not what's on your resume.”

[14]

Scale AI × CAIS / Humanity's Last Exam（征题，对照）

行业年限或在读博士、能出难题

建议 “5+ years of experience in a technical industry job … or are a PhD student or above”。本科生出的题对模型往往太容易

[15]

TalentsAI / 【AI出题专家】法律与合规

学历与院校、一年实务、法考（优先）、培训考试

在读要求博士在读及以上、法学相关，985/211、五院四系或海外法学院优先；在职为本科及以上、1 年一线实务；法考或知名律所、司法机关、大企业法务「优先」。申请后要过培训考试

[4]

腾讯混元智囊团 / （法律）

法律职业资格 / BAR

门槛写「法律职业资格 / BAR」。适合「律师 / 法学研究者 / 法务人员」

[7]

阿里晓天睿士 / 法律 / 美国法

院校、涉外法域、JD/LLM 学生、学历与简历认证

「顶尖法律院校毕业 + 涉外法律资深从业者/JD/llm学生；熟悉美国法等实务体系者优先」。正在招募「美国法、欧盟法等涉外领域的专家」，也招「同学」。流程含学历/简历认证并选择［法律/美国法］

[6][16]

Bencher AI / 法律领域专家

业务方向经验（诉讼、非诉、法务、涉外）

「邀请具备诉讼与争议解决、非诉、企业法务、涉外等领域经验法律工作者 参与评测。」未见年限、法考的进一步原文

[5]

火山引擎 / 豆包 / 大模型测评专家招募

AI 使用经验、可验证成果、定义交付标准

「既懂行业、又真正把 AI 用到深处的人」，三类能力之一即可。法律是「首期重点」行业，未见法考或执业年限

[17]

案牍（Andoo） / 专家咨询合作

3 年以上执业、完整项目核心成员、非诉交易优先

「像给初级律师布置一项任务」，围绕 IPO、PE/VC、并购、基金设立等设计任务、自编虚拟材料包、给参考答案与量化评分标准；1 个月项目制，约 3–5 万元

[30]

幂律智能（MeWork） / 外部专家合作

办过复杂案件/项目的领域专家，或法律+AI 复合专家

业务领域专家 1 个月短期合作 1–5 万元，按深/中/浅三档投入；复合能力专家 3 个月以上，全流程协同

[31]

专家合作之后成果怎么衡量，每家做法也不同。Sara Kubik 写，在 Mercor 做法律训练时，一项关键指标是 AHT，也就是平均处理时长，做得越快越好。[8] Surge 公布过评测集 DAYJOB: Law，专门测有经验的律师能不能处理日常工作里那些凌乱材料，里面有 2638 份案卷、近 1 GB 数据。[18] 创始人 Edwin Chen 说：“models passed the bar exam years ago, but surviving a Tuesday in court is a very different thing.”[19] Harvey 干脆不把众包报价挂在招聘页上，它介绍 BigLaw Bench 时写，评测由 “legal research team, composed of attorneys with experience across a wide range of practice areas and BigLaw firms” 来设计。[20]

价格和结算方式也拉得很开。单看海外，招聘转载里出现过 57 美元一小时的 Mercor 合规岗，[21] Outlier 新加坡页写最高 75 美元，[11] micro1 指南里最高一档「前沿专家项目」写到 100 到 200 美元以上；[14] Humanity's Last Exam 则是入选前 50 题每题 5000 美元，其后 500 题每题 500 美元。[15] 国内这边，连同一家平台的公开挂牌口径都可能打架：TalentsAI 首页卡片写 300 到 600 元一小时，[29] 岗位接口写的是按量 200 到 300 元并按培训文档结算；[4] 另一边，案牍、幂律这类法律 AI 公司则直接把预算写到了按月 1 到 5 万元的项目制。[30][31]

但把这些招募页摊在一起看，大多数平台——尤其是通用型数据平台——底层的假设其实差不多：**先用执照、院校或前任头衔划一道线，再按小时或按题挂个单价，以为合条件的人自然就会进来交数据。**

问题恰恰出在这里。先不说「高质量数据集」本身就没有客观标准，靠简历背书证明不了这批题对模型训练到底有多少效果——「找一位足够资深的律师来出题」，并不等于「得到了对训练有用的数据」。更现实的是，哪怕平台真想找卡片上写的那种顶级合伙人，按件计价的招募页挂出去之后，实际愿意点进来的人，和他们想找的往往不是同一拨。

## 02 | 为什么有些律师愿意一起参与项目合作？

在公开材料里，能看到真实接这类活的律师，多半生意还没完全排满，而且图的也不只是那一小时的现金。

Sara Kubik 是美国印第安纳州自己开所的律师。媒体转述《华尔街日报》的报道写，她会在业务淡季用这类兼职补一份收入，还做过另外两家平台，其中一个 Mercor 项目是为 OpenAI 做的。[9] 她自己在 LinkedIn 上写，这是兼职，若被选上，预期每周至少 15 小时，报酬是 100 到 175 美元一小时；申请时可能要做两场 AI 面试，一场问法律背景，一场测英语。[22] 她说这活 “firmly in the tech domain”，要赶 sprint，常在夜间和周末。[8] 但她也觉得值：「When we teach, we learn.」[8] 媒体转述里还有一句：“It's taught me the limitations of AI.”[9]

有不少商业报道里也描述过不少相似的画像。有律师下班后、周末接单；[23] 一位离开上市公司、自己开业的前总法律顾问也提到，单干时业务有空档，正好用训练来补。[24] 报道给的评价很实在：“The pay is respectable, though hardly Big Law money.”[23][24] 还有律师干脆把钱放在后面，更在乎 remain relevant。[23]

不过，这份活远算不上稳定。Kubik 写，申请人可能完全符合资格，却拿不到 offer，或者投了四个月才等来。[8] Reddit 上有一篇匿名帖，作者自称过去一年只做法律项目，说项目会突然开始、突然结束，工时没法预期；[25] 另一位用户也写，在法律这个方向上，像样的项目不好找，小时数不稳定。[26]

这些个体反馈无法当作行业均值，但足够说明一件事：愿意来写专家数据的人，并不是专业能力不够，而是他们的日程里还挤得出整块空档（淡季、业余时间、单干空窗期），或者正需要通过出题和批改回答，换取对新工具的体感。

## 03 | 那为什么这位律师朋友会给我泼冷水？

回头看找我聊的这位合伙人朋友，他不接合作，最硬的障碍其实不是他挑剔，而是这笔账在他那里怎么都算不平。

第一笔是时间账和职业账。对一个已经过了职业发展爬坡期、有自己稳定获客路径的合伙人来说，平时已经忙到头了，「我根本没有时间」。数据公司就算按题开价，上沿写到一万，[6] 交稿之后如果「又来，又改了改」，时间成本根本收不回来。他算得很明白：哪怕真的腾出一块冗余时间，「肯定不可能是卖给数据公司」，肯定拿去「维护客户、开拓市场」——「还是原有的路径再强化一下，而不是开一个新的路径，除非那个路径特别高的报酬」。

那干脆开高价把他全职挖去模型团队呢？他同样不会动。他现在做的这门律所生意，在他眼里是「长远的一个生意」；全职转去模型团队，干完这一段「就不再需要他了」，对个人职业来说更像一张「one way ticket」。他觉得，中年级甚至部分高年级律师「做个一两年，再回律所，这倒可能接受」，到了他这个位置，代价太大。况且钱也不是唯一对价。「身份比当下的现金收入更重要」，比如一个能进入新圈子的外部顾问身份，有时「比付他一小时」更有吸引力。

第二层，是他对模型和法律工作本身的判断——现有产品能力已经完全够用，继续投入法律数据的效益不高。

他自己是各类AI工具的深度用户。在他看来，通用模型加上自己的材料，「已经够用了」，「并不期待这个模型学会了更多的行业数据之后，发展出更强垂类能力」。他把法律比作打游戏：「只是量大」，像「一堆小怪，特别多」，「不是那种有一个大 boss」，「四面八方来的，你很容易漏掉一两个」。

再往下推一步，他认为交付质量卡在人身上，不在模型缺数据。他改过自己早先的看法：以前以为模型能让「60 分的律师发挥 80 分水平」，后来改成「60 分只能发挥 60 分水平」，只是「只做的更快了」。「人只能吃到自己认知之内的」。他说，「我交出去的任何一个东西，一定是我理解过了」，「我已经吃透了，我才敢交出去」；如果自己都没搞懂模型吐出来的东西就往下交，那是「对客户不负责」。

虽然我认同他的分析，但我其实不完全赞同他把法律数据看成没必要。

他的判断之所以这么笃定，很大程度上因为**他自己用的是当下最好的闭源模型，而且业务判断力已经长在了自己身上**。但站在他的个人工作台之外，情况并不一样：对还没有建立完整判断力的人来说，经过核验的例子、流程和边界依然能托底；放到不同行业、不同类别的模型上——比如受限于安全合规、必须跑在本地环境里的模型，或是更小的垂类模型——现在远没有到天花板，依然有很大的升级空间。在这些地方，高质量数据和针对性评测，还是能起到优化效果的。

只是，这些道理并不能改变他个人的选择。和上一节里那些会接活的律师比，差别不在谁更懂行，而在注意力已经有了去处：Kubik 有淡季，教模型能顺便练自己；[8][9] 他最不缺的是怎么用好 AI，最缺的是时间。账算到这一步，按件计价的合作他一定不会接。

## 04 | 如何成功说服目标合作候选人？

既然在职头部合伙人的日常按件时间买不到，换个思路行不行？

最容易想到的办法是直接向律所合作数据。其实现在也有一些机构会直接和律所层面合作。但律所的问题在于大所示合作制，其中的个体把自己的专业经验贡献给律所的意愿度不高。律所内部连知识管理都未必推得动，指望合伙人把核心经验沉淀出来卖给外部数据公司，几乎没有动力。

那尝试把合适的人挖到数据公司内部可以吗？对照美国的公开报道，AI 实验室确实也在走这条路：绕开机构不愿共享数据的墙，直接雇前员工。[27] Harvey 公开招聘的 Applied Legal Researcher，要求三到七年经验，[28] 对应的也正是他说的中年级「做个一两年」。这条路能跑通，但招进来的是「前」员工和中年级律师，但也不是合伙人级别。

那什么样情况下有机会找到合伙人合作呢？我们探讨了合伙人选律所的逻辑，他打过一个比方，「就像球员俱乐部一样」。「工资是一个层面」，更要看「我的踢法能不能融入这个体系」，自己是「速度型」还是「对抗型」。「俱乐部只是个壳」，「合伙人对俱乐部的依附度是非常低的」。

这句话放到数据平台上，其实把合作门槛点透了：合作模式有很多种**，有些人很难只以「按题交付的外包手」身份进场。** 他看的是这个体系里有没有适合他踢法的位置、能不能用上他的专长、给他带来对应的身份和圈层价值。

这方面，其实国内的法律 AI 团队已经比通用数据平台先改了一步。

看案牍（Andoo）和幂律智能（MeWork）近期发的外部专家招募，就能看出一个很明显的变化：**它们开始主动把「搭材料、写初稿、跑测试」这些重体力活留在自己产研团队手里，只向外部律师买最稀缺的专业判断。** 案牍在招募里把专家的角色类比成「像给初级律师布置一项任务」，材料包可以用 AI 工具辅助构建，专家核心只负责定义有难度的交易场景，以及制定客观可量化的评分标准，1 个月项目制报酬开到 3 到 5 万元。[30]

幂律拆得更细：它先把专家分成短期的「业务领域专家」和长期的「复合能力专家」（3 个月以上、每周 2–3 个全天，需要既懂法律又搭过 AI 工作流）；针对不懂技术、时间有限的业务领域专家，又专门给出三档投入——每周两三个半天、每周 4–8 小时，甚至每周只出 1–2 小时交出已有办案指引并抽样看结果——而且直接把分工挑明：**「法律上的判断由你来做；检索、整理、写初稿和测试由我们来做」**，1 个月合作报酬 1 万到 5 万元，外加 3 个月到 1 年的 MeWork 会员权益。[31]

把时间块切到每周 1–2 小时，或者把琐碎的起草测试接走，这确实比让律师「出完题又来又改了改」合理得多。按这个门槛，三五年以上、深度办过完整非诉或诉讼项目的实务骨干和中年级律师，是很可能接得住的。

但真把尺子放到我那位专业律师朋友身上，1 到 5 万元的项目费依然算不上强现金激励，买不到他用来见客户的时间。想真正把这一层的人请进来，角色还得再往上拆一层：他不该去填「出题和改答案」的交付表，更合理的用法是让他站在更前面、更轻的位置上——比如做阶段性顾问，帮忙定义什么才是业务里真正没解决的难题、把关最关键的评测边界，或者像 Humanity's Last Exam 那样把署名和共同作者的位置给出来，[15] 用身份、产品参与权和新的圈层入口去交换他的判断力。

招募页上当然可以继续写「专家」。但挂出去之前，最好先想明白：谁是专家，机构开出来的价钱、分工和位置，到底买得起谁的注意力。

## 引用来源

1. Mercor，法律专家总览页。2026 年 11 月 25 日（北京时间）打开。https://www.mercor.com/experts/lawyers/

2. Mercor，Legal Expert 岗位页（含挂牌 $100–150/小时、执照等要求）。2026 年 11 月 25 日打开。https://work.mercor.com/jobs/list_AAABodda7rBOuu8-efdMp5zh/law-expert

3. Surge AI，精英专家岗位页（含 Constitutional Lawyer）。2026 年 11 月 25 日打开。https://surgehq.ai/workforce

4. TalentsAI，官方接口「【AI出题专家】法律与合规领域」（GET /api/v1/expert/jobs/93，2026 年 11 月 3 日更新），对应页面 https://www.talents-ai.com/jobs/93 。2026 年 11 月 25 日及 26 日核对。接口：https://www.talents-ai.com/api/v1/expert/jobs/93

5. Bencher AI，【工作力计划】真实工作场景 - 法律领域专家岗位卡。2026 年 11 月 25 日打开。https://bencherai.com/jobs?job=102

6. 晓天睿士（SIRISER）法律方向官方招募文案（作者收到 / 用户提供）。文中法律专项的要求、流程和「100–10000元/题」出自此文案，未见独立的公开网页 URL。

7. 腾讯混元智囊团官网。2026 年 11 月 25 日打开。https://hyexpert.tencent.com/

8. Sara Kubik，LinkedIn 帖（含推荐链接），2026 年 6 月 20 日。https://www.linkedin.com/posts/sarakubik_ai-aitraining-activity-7474124104053313536-3Fta

9. Katherine Bindley，《Job Seekers Find a New Source of Income: Training AI to Do Their Old Roles》，《华尔街日报》，约 2026 年 1 月 12 日。本次核对的是公开转述页：http://www.thelowdownblog.com/2026/01/the-newest-gig-economy-training-ai-to.html 。原报：https://www.wsj.com/tech/ai/training-ai-job-seekers-contractors-1a7bd492 （付费墙，本次未打开原文）

10. Mercor，AI 面试说明。2026 年 11 月 25 日打开。https://talent.docs.mercor.com/support/ai-interview

11. Outlier，新加坡法律专家页。2026 年 11 月 25 日打开。https://outlier.ai/experts/law-sgp

12. Snorkel AI，Law Expert Community。2026 年 11 月 25 日打开。https://snorkel.ai/expert-community/law/

13. Handshake，《Handshake AI Fellowship Overview / FAQs》。2026 年 11 月 25 日打开。https://support.joinhandshake.com/hc/en-us/articles/32264709473303-Handshake-AI-Fellowship-Overview-FAQs-for-EDU-Partners

14. micro1，《Complete guide to AI training jobs》费率指南。2026 年 11 月 25 日打开。https://www.micro1.ai/experts-guide/complete-guide-to-ai-training-jobs

15. Scale AI，Humanity's Last Exam 介绍（含征题要求、奖金和共同作者）。2026 年 11 月 25 日打开。https://scale.com/blog/humanitys-last-exam

16. 晓天睿士专家社区，《晓天睿士专家入驻流程指引，请查收！》，微信公众号，2026 年 9 月 21 日。https://mp.weixin.qq.com/s/duyPvW4XG94zb0dqnIOn7A

17. 火山引擎开发者社区，《豆包大模型测评招募丨寻找行业资深 AI 实践者》，2026 年 8 月 19 日。本次打开并摘录正文的是转载页：https://jishuzhan.net/article/2090011650311995393 。掘金、InfoQ 同题页当时未载出正文。

18. Surge AI 官方账号 @HelloSurgeAI，关于 DAYJOB: Law 的帖子，2026 年 11 月 18 日（北京时间 11 月 19 日）。https://x.com/HelloSurgeAI/status/2123100028549882305

19. Edwin Chen（@echen，Surge AI 创始人），2026 年 11 月 18 日（北京时间 11 月 19 日）。https://x.com/echen/status/2123104608515953145

20. Harvey，《Introducing BigLaw Bench》。https://www.harvey.ai/blog/introducing-biglaw-bench

21. Remote Jobs（@RemoteJob_Daily），Mercor「Legal & Compliance Professional · $57/hr」招聘转载，2026 年 11 月 5 日。https://x.com/RemoteJob_Daily/status/2118131500306550869

22. Sara Kubik，LinkedIn 帖（含推荐链接；含 $100–175/小时、每周至少 15 小时、两场 AI 面试），2026 年 5 月 21 日。https://www.linkedin.com/posts/sarakubik_lawyer-friends-interested-in-a-side-hustle-activity-7463245703453085697-CeIa

23. Business Insider，《Lawyers moonlighting in AI training》（律师夜间和周末做 AI 训练），2026 年 7 月 2 日。https://www.businessinsider.com/lawyers-moonlighting-ai-training-mercor-micro1-2026-7

24. Business Insider，前 Five Below 总法律顾问自述，2026 年 9 月 28 日。https://www.businessinsider.com/lawyer-ai-training-left-corporate-micro1-revenue-private-practice-2026-9

25. Reddit 匿名用户帖，Happy lawyer on Mercor，r/mercor_ai，约 2026 年 7 月。https://www.reddit.com/r/mercor_ai/comments/1vbqfjb/happy_lawyer_on_mercor/

26. Reddit 用户 u/Neat_Bathroom139，r/WFHJobs 评论，2025 年 6 月 14 日。https://www.reddit.com/r/WFHJobs/comments/1la45am/list_of_all_companies_in_the_data_annotation_space/

27. TechCrunch，《How AI labs use Mercor to get the data companies won't share》，2025 年 10 月 29 日。https://techcrunch.com/2025/10/29/how-ai-labs-use-mercor-to-get-the-data-companies-won-t-share/

28. 转载岗位页：Harvey Applied Legal Researcher（三到七年经验等要求出自此页，非 Harvey 官网正文）。https://www.inferencejobs.com/companies/harvey/jobs/53806ab857974f4d8892e95a269a1838-applied-legal-researcher

29. TalentsAI 官网首页领域卡片（「法律与合规 ¥300～600 /小时」）。2026 年 11 月 26 日（北京时间）打开。https://www.talents-ai.com/

30. 案牍（AutoDocs / Andoo），律师专家咨询合作招募。https://mp.weixin.qq.com/s/0mdLLeD5NdSfVDapBr8gog

31. 幂律智能（MeWork 产研团队），《外部专家合作邀请：共同探索法律 AI 未知之境》，微信公众号，2026 年 11 月（2026 年 11 月 26 日打开）。https://mp.weixin.qq.com/s/rftWCLsxCvr9iIPtpjbTRQ
