# kotoba-skills

**English** · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

Get personal study advice from an AI, based on your own record in [ことば](https://apps.apple.com/app/id6834811282), the JLPT N5–N1 vocabulary flashcard app.

ことば can export your study record as a short text file. Give it to an AI and it acts as your JLPT vocabulary coach. It will:

- tell you how your study is going, using your real numbers, and which settings to change in the app
- explain your most-forgotten words side by side (same reading, similar kanji, similar meaning), with ways to remember them
- write a short Japanese reading at your level, using the words you keep forgetting
- quiz you on those words in new sentences and mark your answers
- compare two exports and show your progress

You don't need to install anything or be technical. Choose the way that fits you:

| You use… | Do this |
|---|---|
| ChatGPT, Claude, Gemini or another chat AI, in an app or a browser | **[Way 1](#way-1-paste-into-a-chat-ai-no-setup)**: copy and paste. Nothing to install. |
| Claude Code, Codex, Cursor or another AI agent | **[Way 2](#way-2-the-kotoba-study-coach-skill-for-ai-agents)**: install the skill once for a more thorough coach. |

## Way 1: paste into a chat AI (no setup)

1. Update ことば to **2.4 or later**.
2. Open the **Report** tab, then **Insights**, and scroll to the bottom.
3. Tap **Analyse with AI › Export for AI**.
4. Leave **Include the Prompt** on and tap **Copy**.
5. Open ChatGPT, Claude, Gemini or any chat AI, paste, and send.

The AI answers in four parts: a diagnosis, your tricky words explained, a short reading with questions, and what to change in the app next week. Then keep the conversation going, for example:

- "Quiz me on these words, one at a time."
- "Explain 掃く and 吐く again, more simply."
- "Make the reading easier."

<p>
  <img src="docs/images/export-card.jpg" width="260" alt="The card at the bottom of Insights">
  <img src="docs/images/export-sheet.jpg" width="260" alt="The export sheet with Copy and Share">
</p>

*Screens shown in Japanese. Your app shows the names in your language; see [the table below](#languages).*

## Way 2: the kotoba-study-coach skill, for AI agents

A *skill* is a set of instructions an AI agent loads when it needs them. This one teaches the agent:

- exactly how the ことば report is built
- which settings the app has
- five ways to coach you: diagnosis, tricky-word clinic, readings, quizzes, and progress between two reports

**Claude Code:** type these two commands in a session.

```
/plugin marketplace add peifengdev/kotoba-skills
/plugin install kotoba-study-coach@kotoba-skills
```

**Other agents that read `SKILL.md` (Codex, Cursor, Antigravity…):** download this repository (**Code › Download ZIP** on GitHub). Copy the folder `plugins/kotoba-study-coach/skills/kotoba-study-coach` into your agent's skills folder, for example `~/.claude/skills/` or `~/.codex/skills/`.

Then:

1. In ことば, tap **Share** instead of Copy and save the file (`kotoba-report-YYYY-MM-DD.md`) to your working folder. You can switch **Include the Prompt** off, because the skill has its own instructions.
2. Ask, for example:
   - "Here's my latest ことば report. How am I doing?"
   - "Make me a reading with my tricky words."
   - "Quiz me on the words I missed this week."
   - "Compare kotoba-report-2026-11-10.md with kotoba-report-2026-12-10.md."

Export once a week or once a month and keep the files: comparing them shows your progress.

## Languages

**The app.** ことば's interface comes in 9 languages, and word meanings in English, Simplified Chinese or Traditional Chinese.

**The AI's answer:**

- **Way 1:** the AI answers in your app's interface language. The prompt is written in Japanese, English, Simplified Chinese and Traditional Chinese. For Spanish, French, Portuguese, German and Dutch, the prompt is in English and asks the AI to answer in your language.
- **Way 2:** the skill answers in the language you write to it in.

**Always the same:** the report itself keeps English headings with the Japanese words, whatever your language. Every AI reads it the same way.

The buttons on the way to the export, in each interface language:

| Interface language | Tab › page | Card › button | Switch | Copy / Share |
|---|---|---|---|---|
| 日本語 | レポート › 分析 | AI で詳しく分析 › AI 分析用に書き出す | プロンプトを含める | コピー / シェア |
| English | Report › Insights | Analyse with AI › Export for AI | Include the Prompt | Copy / Share |
| 简体中文 | 报告 › 分析 | 用 AI 深入分析 › 导出给 AI 分析 | 包含提示词 | 复制 / 分享 |
| 繁體中文 | 報告 › 分析 | 用 AI 深入分析 › 匯出給 AI 分析 | 包含提示詞 | 拷貝 / 分享 |
| Español | Informe › Análisis | Analizar con IA › Exportar para IA | Incluir el prompt | Copiar / Compartir |
| Français | Rapport › Analyse | Analyser avec l’IA › Exporter pour l’IA | Inclure le prompt | Copier / Partager |
| Português | Relatório › Análise | Analisar com IA › Exportar para IA | Incluir o prompt | Copiar / Compartilhar |
| Deutsch | Bericht › Analyse | Mit KI analysieren › Für KI exportieren | Prompt einschließen | Kopieren / Teilen |
| Nederlands | Rapport › Analyse | Analyseren met AI › Exporteren voor AI | Prompt toevoegen | Kopiëren / Deel |

To change the interface language: **Settings › Appearance › Language**.

## Questions

**Is my data sent anywhere?**
No. The file is made on your phone. It goes only where you paste or share it yourself. It holds:

- your progress, accuracy and review schedule
- the words you find hard

It holds no name, Apple ID or account. See [what's in it](plugins/kotoba-study-coach/skills/kotoba-study-coach/references/report-format.md) and a [sample](examples/sample-report.md).

**Does it cost anything?**
The export and the skill are free. Free plans of the chat AIs handle the file, which is about 6,000–9,000 characters.

**Which AI should I use?**
Any recent one works. The prompt and the data are the same for all of them.

**There's little to see in my report.**
Study for a few days first. Some numbers, such as tricky words and actual retention, appear only after reviews spread over several days.

**Can I make the advice better?**
Export again every week and paste both files, or use Way 2 and ask for a comparison.

## License

[MIT](LICENSE). Feedback: root@wangpeifeng.com or [GitHub issues](https://github.com/peifengdev/kotoba-skills/issues).
