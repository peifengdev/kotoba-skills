# What the learner can change in ことば

Name settings exactly as the app shows them in Japanese, and add a translation in the user's language. The app's interface can be in Japanese, English, Chinese, Spanish, French, Portuguese, German or Dutch. When the report's `interface_language` isn't `ja`, give the Japanese name and add "(in your language: …)" only if you are sure of the translation.

## Settings (設定)

| Setting | Where | Values | Recommend when |
|---|---|---|---|
| 目標の定着率 (target retention) | 設定 › 記憶モデル | 85% (relaxed), 90% (standard), 95% (focused) | 85% when reviews pile up or time is short: roughly a third to a half fewer reviews, at the cost of recalling a little less. 95% in the last weeks before an exam, and only if the learner can take about twice the reviews. Not a first resort: check the memory model and the review backlog first |
| ふりがなを表示 (show furigana) | 設定 › 学習 | on / off | Turn off once N5–N4 readings are secure, to practise reading kanji; especially when the reading card (読み) is the weak one. Also switchable on each card |
| 品詞を表示 (show parts of speech) | 設定 › 学習 | on / off | One part of speech is much weaker: on helps notice it |
| 意味の言語 (meaning language) | 設定 › 学習 | English, 简体中文, 繁體中文 | Only if the user asks |
| 答え表示時に読み上げ (read aloud on the answer) | 設定 › 音声 | on / off | Listening or pitch is a goal, or the learner confuses same-reading words |
| 復習リマインダー (review reminder) | 設定 › 通知 | on / off, with a time | Fewer than 4 study days in 7. Set it to the best time of day from the report |
| 記憶モデル › 今すぐ作る (fit now) | 設定 › 記憶モデル | | `memory_model: standard` with 1,000 or more reviews: runs the fit of the schedule to this learner's own reviews now. The app also does this by itself from 1,000 reviews, and keeps a fit only if it predicts the learner's answers better than the standard model. Worth trying first when actual retention is off the target; it may leave the model standard |

## Study choices

| Choice | Where | Values | Recommend when |
|---|---|---|---|
| New words per session | 学習 tab, under the level, before 学習をはじめる | 5, 10, 20, 50 | New words not sticking (first review under about 80%) or reviews piling up: fewer. Retention above target and reviews kept up: more. A plan gives new words as sessions of these sizes |
| Reviews per session | 単語 tab › 復習, before starting | 10, 20, 30, 50, すべて (all due) | Due reviews exceed what one session clears: more per session, or two sessions a day |
| Level | 学習 tab, the level row | N5 … N1 | Current level 80% or more mastered: start the next |
| 苦手特訓 (tricky-word drill) | 特訓する on the 学習 tab's start card, 単語 tab › 苦手, レポート › 分析 › 苦手な単語, or a level in レポート › 記録 | five words (fewer when fewer are left): the least firmly remembered tricky words not yet cleared today, each through four rounds (the meaning picked out of four, 例文で選ぶ, 読み, 例文で書く). Records nothing: no stage, schedule, petal or streak moves. Due tricky words wait for the review first | Tricky words are 10% or more of mastered words, or misses keep repeating. After the day's reviews, not in place of them |
| 今日の挑戦 (daily challenge) | 学習 tab | 100 mixed N5–N1 words, the same worldwide each day | Motivation or breadth; not for catching up on reviews |
| すでに知っている (already know) | The ⋯ menu on a new word's card, a swipe on a word in the list before the cards, or the word's sheet in レポート › 記録 › a level | marks a word not yet studied as 満開 | The known-already share of new words is high (over about 60%): skips them without reviews |

## What the app does not have

Don't recommend these; the learner would look for them in vain: suspending or deleting a word, editing a card or adding notes, custom decks or own words, choosing the card type or skipping a rung of the ladder, setting an interval by hand, a daily limit on reviews across sessions, grammar or kanji-writing practice, choosing the words or the number of words in 苦手特訓. かなで答える was removed in 2.6: the reading and the spelling are always answered with kana tiles and checked by the app.

## Habits the app supports

- **Swipe grading:** on word → meaning, the only self-graded card: right if remembered, left to see it again in the same session. Encourage an honest left swipe on any doubt; the pick the next day checks it.
- **The ladder:** each word moves through word → meaning, the pick, the reading and the spelling, one card per due day answered right. A missed card comes back at the end of the session and on the next due day.
- **苦手特訓 as practice:** a word right on all four cards is 今日クリア and stays out of the drills until tomorrow; a word missed anywhere comes back in the next drill. Getting a word right only in the drill's もう一度 doesn't clear it. A drill takes 3–4 minutes.
- **The hint (ヒント, the light bulb):** on the reading and spelling cards, shows the first kana. The pick has none. A right answer after the hint is graded "hard", so the word comes back sooner. Using it is honest, not cheating.
- **Grading by speed:** a right answer much slower than the learner's usual is "hard", a much quicker one "easy". The learner never picks a grade by hand.
- **Example sentences:** each has audio. Reading them aloud helps with words that keep being forgotten.
- **Favourites (★):** collect words to look over before an exam.
