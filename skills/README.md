# Agent Skills 目录

本目录收录可直接安装到 **Claude Code / Codex / Antigravity** 等支持 `SKILL.md` 的 Agent 工具中的一线商业与落地判断 Skill。

## Skill 清单

| Skill | 触发时机 | 标准输出 |
| --- | --- | --- |
| [`deal-qualification-review`](deal-qualification-review/SKILL.md) | 客户沟通/会议结束后，判断商机值不值得继续投入 | 六道门成熟度判断、角色缺口、最轻有效下一步、3 个必问问题 |
| [`poc-contract-generator`](poc-contract-generator/SKILL.md) | 客户提出要做 POC，投入工程资源前 | 一页 POC 验证契约（决策问题、证据标准、双方投入、退出路径） |
| [`assess-agent-task-fit`](assess-agent-task-fit/SKILL.md) | 企业内部准备把具体业务任务交给 Agent 前 | 适用结论、风险等级（S1–S4）、最小安全试点与人工确认门 |

## 如何使用

1. **支持 `SKILL.md` 的工具**：将对应 Skill 文件夹复制到你的 Skills 目录即可自动触发。
2. **通用对话工具（ChatGPT / Claude / Kimi 等）**：直接复制对应 `SKILL.md` 正文作为系统指令，附上你的会议纪要或项目背景即可运行。
