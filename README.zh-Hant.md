# kotoba-skills

[English](README.md) · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · **繁體中文**

根據你在 JLPT N5–N1 單字卡 App [ことば](https://apps.apple.com/app/id6834811282) 裡的學習紀錄，讓 AI 給你量身打造學習建議。

ことば 可以把你的學習紀錄匯出成一份簡短的文字檔。把它交給 AI，AI 就成了你的 JLPT 詞彙教練，可以：

- 找出你「為什麼忘」，而不只是「忘了多少」：是新字沒記牢，是隔久了淡忘，還是看得懂卻想不起來
- 告訴你 App 裡具體改哪個設定、改成多少，以及哪個數字應該隨之變好
- 依你實際的學習時間排出未來 7 天的計畫，並算出趕上 JLPT 考試日需要的進度
- 把你最容易忘的單字，和你實際混淆的字（同音、共同漢字、近義）放在一起講清差別
- 用你總是忘記的單字，寫一篇符合你級別的日文小短文
- 用 JLPT 考古題的題型考你，並批改答案
- 比較兩次匯出，檢查上次的建議有沒有見效

不需要安裝任何東西，也不需要懂技術。選一種適合你的方式：

| 你用的是… | 這樣做 |
|---|---|
| ChatGPT、Claude、Gemini 等聊天 AI（App 或網頁都可以） | **[方式 1](#方式-1貼給聊天-ai免準備)**：複製貼上即可，什麼都不用裝 |
| Claude Code、Codex、Cursor 等 AI Agent | **[方式 2](#方式-2kotoba-study-coach-技能給-ai-agent)**：裝一次技能，輔導更深入 |

## 方式 1：貼給聊天 AI（免準備）

1. 把 ことば 更新到 **2.4 或以上**。
2. 打開「**報告**」分頁裡的「**分析**」，滑到最下面。
3. 點「**用 AI 深入分析**」裡的「**匯出給 AI 分析**」。
4. 「**包含提示詞**」保持開啟，點「**拷貝**」。
5. 打開 ChatGPT、Claude、Gemini 等任一聊天 AI，貼上並送出。

AI 會分六個簡短的部分回答：一句話結論、最拖後腿的兩三件事（原因和做法）、先解決的詞、附問題的小短文、本週計畫、下次要比較的數字。之後可以接著聊，例如：

- 「用這些詞一題一題考我」
- 「再簡單一點講講 掃く 和 吐く 的差別」
- 「短文寫得再簡單一點」

<p>
  <img src="docs/images/export-card.jpg" width="260" alt="分析頁最下面的卡片">
  <img src="docs/images/export-sheet.jpg" width="260" alt="附拷貝和分享的匯出面板">
</p>

*截圖是日文介面；你的 App 會顯示你所選語言的名稱，見[下方表格](README.md#languages)。*

## 方式 2：kotoba-study-coach 技能（給 AI Agent）

「**技能**」（Skill）是 AI Agent 在需要時載入的一份說明書。這份技能讓 Agent 知道：

- ことば 報告的結構
- App 裡有哪些設定
- 怎樣從數字裡找出原因，怎樣區分真實差距和偶然波動
- 怎樣依你的母語來講解單字
- 5 種輔導方式：附一週計畫的學習診斷、易忘詞診所、短文、JLPT 題型小測驗、與上次相比的進步

**Claude Code**：在工作階段裡輸入下面兩行。

```
/plugin marketplace add peifengdev/kotoba-skills
/plugin install kotoba-study-coach@kotoba-skills
```

**其他讀取 `SKILL.md` 的 Agent（Codex、Cursor、Antigravity 等）**：在 GitHub 點 **Code › Download ZIP** 下載本儲存庫，把 `plugins/kotoba-study-coach/skills/kotoba-study-coach` 資料夾複製到 Agent 讀取技能的資料夾，例如 `~/.claude/skills/` 或 `~/.codex/skills/`。

然後：

1. 在 ことば 裡點「**分享**」（而不是拷貝），把檔案（`kotoba-report-YYYY-MM-DD.md`）存到工作資料夾。技能有自己的說明，「包含提示詞」可以關掉。
2. 這樣問：
   - 「這是我最新的 ことば 報告，我學得怎麼樣？」
   - 「我為什麼老是忘記單字？」
   - 「7 月考 N4 來得及嗎？」
   - 「用我的易忘詞寫一篇短文」
   - 「用這週答錯的單字考考我」
   - 「比較 kotoba-report-2026-11-10.md 和 kotoba-report-2026-12-10.md」

每週匯出一次並保留檔案。Agent 可以把計畫存在旁邊，下次先檢查計畫有沒有見效。

## 支援的語言

**App**：ことば 的介面支援 9 種語言，單字意思可選英文、簡體中文或繁體中文。

**AI 的回答**：

- **方式 1**：AI 用你 App 的介面語言回答。提示詞有日文、英文、簡體中文、繁體中文四種手寫版本。西班牙語、法語、葡萄牙語、德語、荷蘭語用英文提示詞，並要求 AI 用你的語言回答。
- **方式 2**：技能用你提問時的語言回答。

**所有語言都一樣**：報告正文無論什麼語言，都是英文標題加日文單字，所有 AI 都能同樣讀懂。

各介面語言下匯出路徑上的按鈕名稱，見 [English README 的表格](README.md#languages)。介面語言在「**設定 › 外觀 › 顯示語言**」裡切換。

## 常見問題

**資料會被上傳嗎？**
不會。檔案在你的手機上產生，只會去到你自己貼上或分享的地方。裡面包含：

- 學習進度、正確率和複習安排
- 你的易忘詞

不包含姓名、Apple ID 或帳號。可以看看[內容說明](plugins/kotoba-study-coach/skills/kotoba-study-coach/references/report-format.md)和[範例](examples/sample-report.md)。

**要花錢嗎？**
匯出和技能都免費。檔案大約 1.5 萬字，聊天 AI 的免費版也能處理。

**用哪個 AI 好？**
近期的主流 AI 都可以，提示詞和資料對所有 AI 都一樣。

**報告裡內容很少？**
先學幾天再匯出。易忘詞、實際留存率等資料，需要隔幾天複習之後才會出現。

**怎樣讓建議更準？**
每週匯出一次，把兩份檔案一起貼上；或者用方式 2 讓它做比較。

## 授權

[MIT](LICENSE)。意見回饋：root@wangpeifeng.com 或 [GitHub Issues](https://github.com/peifengdev/kotoba-skills/issues)。
