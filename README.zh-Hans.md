# kotoba-skills

[English](README.md) · [日本語](README.ja.md) · **简体中文** · [繁體中文](README.zh-Hant.md)

根据你在 JLPT N5–N1 单词卡 App [ことば](https://apps.apple.com/app/id6834811282) 里的学习记录，让 AI 给你量身定制学习建议。

ことば 可以把你的学习记录导出成一份简短的文本文件。把它交给 AI，AI 就成了你的 JLPT 词汇教练，可以：

- 找出你「为什么忘」，而不只是「忘了多少」：是新词没记牢，是隔久了淡忘，还是看得懂却想不起来
- 告诉你 App 里具体改哪个设置、改成多少，以及哪个数字应该随之变好
- 按你实际的学习时间排出未来 7 天的计划，并算出赶上 JLPT 考试日需要的进度
- 把你最容易忘的单词，和你实际混淆的词（同音、共同汉字、近义）放在一起讲清区别
- 用你总是忘的单词，写一篇符合你级别的日语小短文
- 用 JLPT 真题的题型考你，并批改答案
- 对比两次导出，检查上次的建议有没有见效

不需要安装任何东西，也不需要懂技术。选一种适合你的方式：

| 你用的是… | 这样做 |
|---|---|
| ChatGPT、Claude、Gemini 等聊天 AI（App 或网页都行） | **[方式 1](#方式-1粘贴给聊天-ai无需准备)**：复制粘贴即可，什么都不用装 |
| Claude Code、Codex、Cursor 等 AI Agent | **[方式 2](#方式-2kotoba-study-coach-技能给-ai-agent)**：装一次技能，辅导更深入 |

## 方式 1：粘贴给聊天 AI（无需准备）

1. 把 ことば 更新到 **2.4 或以上**。
2. 打开「**报告**」标签里的「**分析**」，滑到最下面。
3. 点「**用 AI 深入分析**」里的「**导出给 AI 分析**」。
4. 「**包含提示词**」保持打开，点「**复制**」。
5. 打开 ChatGPT、Claude、Gemini 等任意聊天 AI，粘贴并发送。

AI 会分六个简短的部分回答：一句话结论、最拖后腿的两三件事（原因和做法）、先解决的词、带问题的小短文、本周计划、下次要对比的数字。之后可以接着聊，比如：

- 「用这些词一题一题考我」
- 「再简单点讲讲 掃く 和 吐く 的区别」
- 「短文写得再简单一点」

<p>
  <img src="docs/images/export-card.jpg" width="260" alt="分析页最下面的卡片">
  <img src="docs/images/export-sheet.jpg" width="260" alt="带复制和分享的导出面板">
</p>

*截图是日文界面；你的 App 会显示你所选语言的名称，见[下方表格](README.md#languages)。*

## 方式 2：kotoba-study-coach 技能（给 AI Agent）

「**技能**」（Skill）是 AI Agent 在需要时加载的一份说明书。这份技能让 Agent 知道：

- ことば 报告的结构
- App 里有哪些设置
- 怎样从数字里找出原因，怎样区分真实差距和偶然波动
- 怎样按你的母语来讲词
- 5 种辅导方式：带一周计划的学习诊断、易忘词诊所、短文、JLPT 题型小测验、与上次相比的进步

**Claude Code**：在会话里输入下面两行。

```
/plugin marketplace add peifengdev/kotoba-skills
/plugin install kotoba-study-coach@kotoba-skills
```

**其他读取 `SKILL.md` 的 Agent（Codex、Cursor、Antigravity 等）**：在 GitHub 点 **Code › Download ZIP** 下载本仓库，把 `plugins/kotoba-study-coach/skills/kotoba-study-coach` 文件夹复制到 Agent 读取技能的文件夹，例如 `~/.claude/skills/` 或 `~/.codex/skills/`。

然后：

1. 在 ことば 里点「**分享**」（而不是复制），把文件（`kotoba-report-YYYY-MM-DD.md`）存到工作目录。技能有自己的说明，「包含提示词」可以关掉。
2. 这样问：
   - 「这是我最新的 ことば 报告，我学得怎么样？」
   - 「我为什么老是忘词？」
   - 「7 月考 N4 来得及吗？」
   - 「用我的易忘词写一篇短文」
   - 「用这周答错的单词考考我」
   - 「对比 kotoba-report-2026-11-10.md 和 kotoba-report-2026-12-10.md」

每周导出一次并保存文件。Agent 可以把计划存在旁边，下次先检查计划有没有见效。

## 支持的语言

**App**：ことば 的界面支持 9 种语言，单词意思可选英文、简体中文或繁体中文。

**AI 的回答**：

- **方式 1**：AI 用你 App 的界面语言回答。提示词有日文、英文、简体中文、繁体中文四种手写版本。西班牙语、法语、葡萄牙语、德语、荷兰语用英文提示词，并要求 AI 用你的语言回答。
- **方式 2**：技能用你提问时的语言回答。

**所有语言都一样**：报告正文无论什么语言，都是英文标题加日文单词，所有 AI 都能同样读懂。

各界面语言下导出路径上的按钮名称，见 [English README 的表格](README.md#languages)。界面语言在「**设置 › 外观 › 显示语言**」里切换。

## 常见问题

**数据会被上传吗？**
不会。文件在你的手机上生成，只会去到你自己粘贴或分享的地方。里面包含：

- 学习进度、正确率和复习安排
- 你的易忘词

不包含姓名、Apple ID 或账号。可以看看[内容说明](plugins/kotoba-study-coach/skills/kotoba-study-coach/references/report-format.md)和[样例](examples/sample-report.md)。

**要花钱吗？**
导出和技能都免费。文件大约 1.5 万字，聊天 AI 的免费版也能处理。

**用哪个 AI 好？**
近期的主流 AI 都可以，提示词和数据对所有 AI 都一样。

**报告里内容很少？**
先学几天再导出。易忘词、实际留存率等数据，需要隔几天复习之后才会出现。

**怎样让建议更准？**
每周导出一次，把两份文件一起粘贴；或者用方式 2 让它做对比。

## 许可

[MIT](LICENSE)。意见反馈：root@wangpeifeng.com 或 [GitHub Issues](https://github.com/peifengdev/kotoba-skills/issues)。
