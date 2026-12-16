# `kotoba-report/v2`

The Markdown study report the ことば app exports (レポート › 分析 › AI で詳しく分析). It is generated on the device from the learner's review history. It holds summaries only: no raw review logs, no name, no account.

v2 comes from ことば 2.6, where a word climbs a ladder of four cards and its stage is the number of cards passed. v1 (2.4–2.5) set the stage by FSRS stability and had かなで答える. A v1 report is read by the same rules with the changes in "Reports in v1" at the end.

## Front matter

| Field | Meaning |
|---|---|
| `schema` | `kotoba-report/v2` (or `v1`, see the end) |
| `exported_at` | Export date, `YYYY-MM-DD`, in the learner's time zone |
| `app_version` | ことば version at the export. Answers given before 2.6 followed the old rules even in a v2 report |
| `interface_language` | App language: `ja`, `en`, `zh-Hans`, `zh-Hant`, `es`, `fr`, `pt-BR`, `de`, `nl` |
| `meaning_language` | Language of the word meanings: `en`, `zh` (Simplified), `zh-Hant` |
| `target_level` | The JLPT level the learner studies: `N5` … `N1` |
| `memory_model` | `standard` uses FSRS-6 defaults. `personal` uses FSRS-6 parameters fitted to this learner. The app fits them by itself from 1,000 reviews and keeps them only if they predict the learner's answers better than the defaults |
| `desired_retention` | Target recall rate the schedule aims for: 0.85, 0.9 or 0.95 |
| `true_retention` | Measured recall on reviews at least a day after the previous one, over all the learner's history; `null` if there are too few. The Memory section also gives it for the last 30 days |
| `review_sample` | How many reviews `true_retention` is based on |
| `settings.furigana` | Readings shown over kanji |
| `settings.new_words_per_session` | New words per level session: 5, 10, 20 or 50 |
| `settings.reviews_per_session` | Reviews per review session: 10, 20, 30, 50, or `all` |

## Sections

1. **Instructions for the AI** (optional): the app's built-in prompt for chat AIs, in the interface language.
2. **Overview**:
   - the first study day, the number of days studied and the answers in all
   - study streak (consecutive days, current and longest)
   - words mastered (習得: graduated to review)
   - memory stages of studied words
   - per JLPT level: words, mastered, learning, not started
3. **Activity**, for the last 7 and 30 days:
   - study days
   - estimated study time
   - new words
   - answers (new words and reviews together)
   - accuracy, with the change against the previous period of the same length
   - words that reached 満開
   - daily challenges completed
   
   Then **Day by day**: each of the last 28 days, oldest first (fewer for a newer learner). New words met that day, review answers, accuracy and minutes. A row of – is a day without study.
4. **Memory and review load**:
   - the memory model
   - target vs actual retention, all-time and over the last 30 days
   - for a personal model, how its recall at 30 days compares with the standard model
   - reviews due in the next 7 and 30 days: total, average a day, busiest day. Today's figure includes anything overdue. Later days are a lower bound, because missed words come back sooner.
   - overdue: words that were due before today, and how long the oldest has waited
   - first review of a new word: of each word's first answer a day or more after it was first met, the share recalled. It measures how well new words are taken in.
   
   Then **Recall by time since the word's last answer** (all answers, and the last 30 days), and **How the answers went** over the last 30 days. See "How to read the tables" below.
5. **Weak spots**: accuracy and answer counts
   - by card type, with the median answer time
   - by how the answer is given (self-graded or kana tiles), on the meaning → Japanese and cloze cards
   - by level (when more than one level has been studied)
   - by part of speech, lowest accuracy first, with the words studied and the tricky words in each
   - by time of day
   
   A new word's first sight, and a miss on a card new to the word, are left out of all of these, so they measure memory.
6. **Tricky words (苦手)**: the top 25 tricky words, the least firmly remembered first (lowest S; on a tie, the higher D), with the total count. Columns:
   - word, reading (– when written in kana), level, parts of speech, meaning
   - Answers: every answer given for the word
   - Misses: times it was forgotten after being learned (see FSRS terms)
   - Wrong on: every wrong answer by card type, the first learning included. W→M is word → meaning, pick the choice of the word for an example, read the reading of the kanji, cloze the spelling into an example; M→J is meaning → Japanese, from before 2.6. A miss on a card the word had never had before is left out (see "A new card's first try").
   - Last miss: days ago
   - D, S and Stage (see FSRS terms)
   - Example: the app's example sentence and its translation
   
   Then **Words this learner has studied that look or sound like them**: for each tricky word, the studied words with the same reading and those that share a kanji, the least firmly remembered first. Only words the learner has met are listed, so these are the confusions that can really happen.
   
   Then **More tricky words**: the next 60 as a plain list.
7. **Last 7 days**: words missed (most misses first, at most 15) and words that first reached 満開 (at most 15).
8. A footer with a link to this skill.

## How to read the tables

These are the places where a quick reading goes wrong.

### Accuracy in Activity is not a measure of memory

It counts every answer, and that includes the first card of each new word. A wrong answer there only means the word was new. A learner who adds many new words has a low accuracy and a perfectly good memory. For memory, read `true_retention`, the recall-by-time table and the weak spots, which all leave first sights out.

### Recall by time since the word's last answer

| Row | What it measures |
|---|---|
| first sight of a new word | Nothing is recalled here. "Recalled" is the share of new words the learner knew before the app showed them: their prior knowledge at this level. |
| the same day | The learning steps: a word comes back minutes after it was met or missed. Short-term memory; almost always high. |
| 1–3 days | The first nights, and the ladder's early cards: the pick on day 1 and the reading on day 4 for a word answered right every time. Also the second try of a card missed on its first try, which comes back the next day. Low here means weak first learning, or a new card the learner can't do yet: read it with the card-type table. |
| 4–14 days | Young words: the first spelling (cloze) comes about 7 days after the reading, and words missed later come back within days. A drop here is often the spelling being harder than recognising, not forgetting. Compare with the card-type table. |
| 15–59 days, 60 days or more | Mature words on FSRS's own intervals: the second spelling that makes 満開 comes about 45 days after the first, and every card after that is the spelling. Low here means the intervals are too long for this learner. These rows fill slowly; check the answer counts. |

With a schedule that works, every row from 1–3 days on sits near `desired_retention`. The two right-hand columns give the last 30 days, to show a change.

### How the answers went

The app grades each answer by itself. On word → meaning the learner says right or wrong; on the other cards the app checks the choice or the tiles.

- **wrong**: graded "again".
- **right but slow or with the hint**: "hard". The answer took over 2.5× the learner's usual time, or used the hint (the first kana, on the reading and spelling cards), or a tile was taken back.
- **right**: "good".
- **right and quick**: "easy". Under half the usual time.

A large slow-or-hint share means many words are known only shakily.

### Card types follow the ladder

The learner doesn't choose the card type. Each word climbs one card at a time, one rung per due day it is answered right:

| Card | Asked at | Passing it makes |
|---|---|---|
| word → meaning | a new word | つぼみ |
| pick (例文で選ぶ) | つぼみ | 咲き始め |
| read (読み) | 咲き始め; skipped for words written in kana, which go from つぼみ to 五分咲き on the pick | 五分咲き |
| cloze, spelled (例文で書く) | 五分咲き | 七分咲き |
| cloze again, after FSRS's own gap | 七分咲き | 満開 |
| cloze | 満開 and after | stays 満開 |

For a word answered right every time, the cards come on days 0, 1, 4 and 11, and 満開 on about day 56: gaps are capped at 1, 3 and 7 days while a word climbs, and FSRS sets them after that. A miss keeps the stage and asks the same card next time; the same card missed on two due days running takes the word one rung down. Practice of words not yet due (お気に入り, a part of speech) asks the current card and goes to FSRS, but never moves the ladder. もう一度 (the missed words again, after a session) and 苦手特訓 record nothing (see "苦手特訓 is not in the report").

So the card-type table follows where the learner's words are. Early on there are few cloze answers: that is their stage, not a choice to avoid them. A mature learner's answers are mostly cloze.

### A new card's first try

When a word reaches a card it has never had (the pick, the reading or the spelling), a miss on the first try counts as not yet learned, not forgotten: FSRS is left alone, the card comes back the next day, and the miss is left out of the whole report (Misses, Wrong on, the recall table, the weak spots, `true_retention`). A right first try counts as usual. So the pick, reading and cloze accuracies read somewhat high, most for a learner whose words are still climbing; the second try, the next day, lands in the 1–3 days row.

### 苦手特訓 is not in the report

From 2.6 a drill takes the five least firmly remembered tricky words (due words that haven't been answered today wait for the review) through all four cards in rounds: the meaning picked out of four, the pick (例文で選ぶ), the reading (読み, not for kana words) and the spelling (例文で書く). A missed card comes back once at the end of its round. Nothing from a drill is recorded: no stage, S, D, Misses or due date moves, and it is no study day, so it gives no petal and doesn't keep the streak. The app keeps the drill's own tally on the device only, and the report doesn't carry it.

So drill answers are in none of the counts, accuracies, Day by day or the streak. A learner who drills a lot studies more than the report shows; ask rather than guess. A tricky word leaves the list only through reviews (S reaching 15 days), so the drill's effect shows at the next review, not in the drill.

### By how the answer is given

Counted on the meaning → Japanese and cloze cards. From 2.6 the cloze is always spelled with kana tiles, and meaning → Japanese is no longer asked, so a self-graded row comes only from answers given before 2.6, when かなで答える could be off. The two rows then compare different months and different cards as well as different methods: don't read a gap between them as the effect of self-grading.

## Terms

### Memory stages

The app shows each word's stage as a cherry blossom opening. From 2.6 the stage is the number of ladder cards passed:

| Stage | Reading | The word has passed |
|---|---|---|
| つぼみ | bud | nothing yet, or word → meaning |
| 咲き始め | starting to bloom | the pick: it is recognised in a sentence |
| 五分咲き | half open | the reading (a kana word: the pick) |
| 七分咲き | mostly open | the spelling into a sentence |
| 満開 | full bloom | the spelling again, after a gap of a month or more |

Words studied before 2.6 kept the stage their stability gave them then (under 4 days 咲き始め, under 15 五分咲き, under 60 七分咲き, 60 or more 満開) and climb on from there. すでに知っている puts a word straight at 満開.

### Card types

- **word → meaning** (単語→意味): the learner sees the Japanese word and recalls its meaning, then grades themself. Recognition.
- **pick** (例文で選ぶ): an example sentence with the word blanked out and its translation; the learner picks the word out of four of the same level and part of speech. Recognition in context, checked by the app.
- **read** (読み): the kanji word; the learner spells its reading with kana tiles. Checked by the app.
- **cloze** (例文で書く, called sentence cloze before): the example sentence with a blank and its translation; the learner spells the word with kana tiles. Production, checked by the app. Each sentence card asks a different one of the word's three examples.
- **meaning → Japanese** (意味→日本語): before 2.6 only. The learner saw the meaning and recalled the word. Production.

### FSRS terms

- **S, stability**: days until the chance of recall falls to 90%.
- **D, difficulty**: from 1 (easy) to 10 (hard). It rises with each miss.
- **Misses (lapses)**: times a word was forgotten after it had been learned.
- **Tricky (苦手)**: a word with S under 15 days that has been missed at least twice, or missed once with D of 6.8 or more, or kept hard (D of 8 or more after 3 reviews). Not by the stage: on the ladder a miss keeps the stage, so a word forgotten often can still be in bloom. Listed by S, lowest first (on a tie, the higher D), so a word forgotten in today's review comes first; Misses only decide whether a word is tricky, not its place. It leaves the list when S reaches 15 days.

### Accuracy

An answer counts as correct unless it was graded "again": a left swipe or もう一度, a wrong choice, or a wrong tile or わからない. An answer that used the hint or was slow still counts as correct; it is only graded "hard".

`true_retention` is the stricter figure: only answers a day or more after the word's previous answer, so neither first sights nor same-day repeats are in it.

## Reports in v1

`schema: kotoba-report/v1` comes from ことば 2.4–2.5. Read it with these changes:

- **Stages followed stability S**: つぼみ still in learning steps, 咲き始め under 4 days, 五分咲き 4–15, 七分咲き 15–60, 満開 60 or more. Tricky words were those below 七分咲き, and the list put most misses first, then D, then low S; the order of a v1 and a v2 list doesn't compare.
- **Cards followed the stage**: つぼみ and 咲き始め got word → meaning, 五分咲き meaning → Japanese, 七分咲き and 満開 mostly the cloze with the other two mixed in. A missed word fell back as far as its stability fell. In the recall table, the 4–14 days row was where the card turned to meaning → Japanese, so a drop there was often the harder card.
- **No pick or reading card**, and no first-try rule: every miss counted.
- **`settings.kana_tiles`**: かなで答える. On, the meaning → Japanese and cloze cards were spelled with kana tiles; off, they were self-graded. The setting is gone from 2.6.

Comparing a v1 report with a v2 one (workflow E): counts, retention, recall by time and the activity figures compare directly. The stages and the card-type table don't: say that stages changed meaning with 2.6 rather than reading a jump as progress or loss.
