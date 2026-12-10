# kotoba-skills

[English](README.md) · [日本語](README.ja.md) · **简体中文**

为 [ことば](https://apps.apple.com/app/id6834811282)（用 FSRS-6 安排复习的 JLPT N5–N1 单词卡 App）准备的 Agent 技能。

## kotoba-study-coach

读取 ことば 导出的学习报告，和你一起复盘的 JLPT 词汇教练：

- **诊断**：根据你的真实数据看学习状况，并建议 App 里该调整的设置（目标留存率、かなで答える、每次的单词数、提醒等）。
- **易忘词诊所**：把最容易忘的单词按混淆原因归类（同音、同汉字、近义），附上记忆方法。
- **用你的单词写的短文**：用易忘词和最近答错的词，写一篇符合你级别的小短文，附理解题和翻译。
- **新语境小测验**：在没见过的句子里考你的薄弱单词，逐题批改。
- **两份报告对比**：进步在哪里、攻克了哪些易忘词、学完当前级别的预计进度。

### 1. 导出报告

在 ことば（2.4 及以上）里打开 **报告 › 分析 › 用 AI 深入分析 › 导出给 AI 分析**，然后 **复制** 或 **分享**（保存为 `kotoba-report-YYYY-MM-DD.md`）。

报告在本机生成，只包含汇总信息：学习进度、正确率、复习量和你的易忘词。不含姓名或账号，除非你自己分享，否则不会发送到任何地方。可以看看[格式说明](plugins/kotoba-study-coach/skills/kotoba-study-coach/references/report-format.md)和[样例](examples/sample-report.md)。

### 2a. 不用技能：直接贴给聊天 AI

保持 **包含提示词** 打开，把报告粘贴到 ChatGPT、Claude、Gemini 等任意聊天 AI 即可。开头的提示词会告诉 AI 怎么读数据、怎么回答。

### 2b. 使用技能：在 Agent 里用

**Claude Code**

```
/plugin marketplace add peifengdev/kotoba-skills
/plugin install kotoba-study-coach@kotoba-skills
```

**其他读取 `SKILL.md` 的 Agent**（Codex、Cursor、Antigravity 等）：把 `plugins/kotoba-study-coach/skills/kotoba-study-coach/` 复制到 Agent 读取技能的文件夹，例如 `~/.claude/skills/` 或 `~/.codex/skills/`。

把导出的文件放进工作目录（**包含提示词** 可以关掉），然后这样问：

- 「这是我最新的 ことば 报告，我学得怎么样？」
- 「用我的易忘词写一篇短文」
- 「用这周答错的单词考考我」
- 「对比 kotoba-report-2026-11-10.md 和 kotoba-report-2026-12-10.md」

## 许可

[MIT](LICENSE)
