# Fumio 的 Agent 技能仓库

从两个顶级开源仓库中挑选的技能，原文件未改动：

- [mattpocock/skills](https://github.com/mattpocock/skills)（GitHub 33 万+ 星，MIT）—— grill-me、handoff
- [github/awesome-copilot](https://github.com/github/awesome-copilot)（GitHub 官方社区仓库，4.1 万+ 星，MIT）—— meeting-minutes

## 技能清单

| 技能 | 作用（一句话） |
| --- | --- |
| `grill-me` + `grilling` | 派活/定方案之前，agent 先反过来盘问你，把需求问透了再动手，少返工。`grill-me` 是入口，它会调用 `grilling`，所以两个要一起装。 |
| `handoff` | 把当前对话整理成一份交接文档，换一个 agent 或隔天接着干时，对方读完就能接上。文档默认存到系统临时目录，不进仓库；写之前会抹掉密钥、密码等敏感信息。 |
| `meeting-minutes` | 把会议转写稿/记录整理成标准纪要：固定 12 段格式，决议带理由，待办必须有负责人＋截止日期＋验收标准，不知道的标 TBD 不许编。适合飞书妙记转写稿 → 纪要这条流程。 |

## 怎么用

- **Claude Code / Codex 等支持 SKILL.md 的 agent**：把 `skills/` 下对应的文件夹复制到该 agent 的技能目录（例如 Claude Code 的 `~/.claude/skills/`），或在项目里引用。
- **自己的 DeepSeek agent（飞书那套）**：把对应 `SKILL.md` 的内容作为技能/提示词配置进 agent 即可。`grill-me` 记得连 `grilling` 一起给。
- 触发方式：这两个技能都是“手动点名”型，agent 不会自己乱用。在对话里输入 `/grill-me` 或 `/handoff`（或直接说“先盘问我”“写个交接单”）来调用。

## 出处与协议

- `grill-me` / `grilling` / `handoff`：原作者 Matt Pocock — https://github.com/mattpocock/skills
- `meeting-minutes`：来自 GitHub 官方社区仓库 — https://github.com/github/awesome-copilot
- 协议：均为 MIT（见仓库根目录 `LICENSE`），可自由使用、修改和商用，保留版权声明即可。
