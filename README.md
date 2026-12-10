# kotoba-skills

**English** · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md)

Agent skills for [ことば](https://apps.apple.com/app/id6834811282), a JLPT N5–N1 vocabulary flashcard app with FSRS-6 spaced repetition.

## kotoba-study-coach

A JLPT vocabulary coach that reads the study report ことば exports and works with you on it:

- **Diagnosis:** how your study is going, with your actual numbers, and what to change in the app (target retention, かなで答える, words per session, reminders…).
- **Tricky-word clinic:** your most-forgotten words grouped by what makes them confusing (same reading, shared kanji, near-synonyms), with memory hooks.
- **A reading made from your words:** a short passage at your level that uses your tricky and recently missed words, with questions and a translation.
- **Quiz in new contexts:** questions on your weak words in sentences you haven't seen, marked one at a time.
- **Progress between two reports:** what improved, which tricky words you've overcome, and your pace toward finishing a level.

### 1. Export your report

In ことば (2.4 or later): **レポート › 分析 › AI で詳しく分析 › AI 分析用に書き出す**, then **コピー** or **シェア** (saves `kotoba-report-YYYY-MM-DD.md`).

The report is made on your device and holds summaries only: your progress, accuracy, review load and the words you find hard. It holds no name or account, and nothing is sent anywhere unless you share it yourself. See the [format](plugins/kotoba-study-coach/skills/kotoba-study-coach/references/report-format.md) and a [sample](examples/sample-report.md).

### 2a. No skill needed: paste it into a chat AI

Leave **プロンプトを含める** on and paste the report into ChatGPT, Claude, Gemini or any chat AI. The prompt at the top tells it how to read the data and what to answer.

### 2b. With the skill, in an agent

**Claude Code**

```
/plugin marketplace add peifengdev/kotoba-skills
/plugin install kotoba-study-coach@kotoba-skills
```

**Other agents that read `SKILL.md`** (Codex, Cursor, Antigravity…): copy `plugins/kotoba-study-coach/skills/kotoba-study-coach/` into the skills folder your agent reads, for example `~/.claude/skills/` or `~/.codex/skills/`.

Then put the exported file in your working folder (switch **プロンプトを含める** off if you like) and ask, for example:

- "Here's my latest ことば report. How am I doing?"
- "Make me a reading with my tricky words."
- "Quiz me on the words I missed this week."
- "Compare kotoba-report-2026-11-10.md with kotoba-report-2026-12-10.md."

## License

[MIT](LICENSE)
