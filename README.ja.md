# kotoba-skills

[English](README.md) · **日本語** · [简体中文](README.zh-Hans.md)

[ことば](https://apps.apple.com/app/id6834811282)（FSRS-6 で復習を組む JLPT N5〜N1 の単語カードアプリ）のためのエージェントスキルです。

## kotoba-study-coach

ことば が書き出す学習レポートを読んで、一緒に学習を見直す JLPT 語彙コーチです。

- **診断**：実際の数字をもとに学習の様子を見て、アプリで変えるとよい設定（目標の定着率、かなで答える、1 回の単語数、リマインダーなど）を提案します。
- **苦手単語クリニック**：忘れやすい単語を、まぎらわしさの種類（同じ読み、同じ漢字、似た意味）でまとめ、覚え方を添えます。
- **自分の単語でできた読み物**：苦手な単語と最近まちがえた単語を使った、レベルに合う短い文章。問題と訳つき。
- **新しい文脈での小テスト**：見たことのない文で苦手な単語を出題し、1 問ずつ採点します。
- **2 つのレポートの比較**：伸びたところ、克服した苦手単語、レベルを終えるまでのペース。

### 1. レポートを書き出す

ことば（2.4 以降）で **レポート › 分析 › AI で詳しく分析 › AI 分析用に書き出す** を開き、**コピー** または **シェア**（`kotoba-report-YYYY-MM-DD.md` を保存）します。

レポートは端末の中で作られ、学習の進み具合・正答率・復習の量・苦手な単語などのまとめだけが入っています。名前やアカウントは含まれず、自分でシェアしない限りどこにも送信されません。[形式](plugins/kotoba-study-coach/skills/kotoba-study-coach/references/report-format.md)と[サンプル](examples/sample-report.md)もどうぞ。

### 2a. スキルなし：チャット AI に貼り付ける

**プロンプトを含める** をオンのまま、ChatGPT・Claude・Gemini などに貼り付けるだけ。先頭のプロンプトが、データの読み方と答え方を AI に伝えます。

### 2b. スキルあり：エージェントで使う

**Claude Code**

```
/plugin marketplace add peifengdev/kotoba-skills
/plugin install kotoba-study-coach@kotoba-skills
```

**`SKILL.md` を読むほかのエージェント**（Codex、Cursor、Antigravity など）：`plugins/kotoba-study-coach/skills/kotoba-study-coach/` を、エージェントが読むスキルのフォルダ（例：`~/.claude/skills/`、`~/.codex/skills/`）にコピーします。

書き出したファイルを作業フォルダに置き（**プロンプトを含める** はオフでも構いません）、たとえばこう頼みます。

- 「最新の ことば のレポートです。学習の様子はどう？」
- 「苦手な単語で読み物を作って」
- 「今週まちがえた単語でテストして」
- 「kotoba-report-2026-11-10.md と kotoba-report-2026-12-10.md を比べて」

## ライセンス

[MIT](LICENSE)
