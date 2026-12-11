# `kotoba-report/v1`

The Markdown study report the ことば app exports (レポート › 分析 › AI で詳しく分析). It is generated on the device from the learner's review history. It holds summaries only: no raw review logs, no name, no account.

## Front matter

| Field | Meaning |
|---|---|
| `schema` | `kotoba-report/v1` |
| `exported_at` | Export date, `YYYY-MM-DD`, in the learner's time zone |
| `app_version` | ことば version |
| `interface_language` | App language: `ja`, `en`, `zh-Hans`, `zh-Hant`, `es`, `fr`, `pt-BR`, `de`, `nl` |
| `meaning_language` | Language of the word meanings: `en`, `zh` (Simplified), `zh-Hant` |
| `target_level` | The JLPT level the learner studies: `N5` … `N1` |
| `memory_model` | `standard` uses FSRS-6 defaults. `personal` uses FSRS-6 parameters fitted to this learner. The app fits them by itself from 1,000 reviews and keeps them only if they predict the learner's answers better than the defaults |
| `desired_retention` | Target recall rate the schedule aims for: 0.85, 0.9 or 0.95 |
| `true_retention` | Measured recall on reviews at least a day after the previous one, over all the learner's history; `null` if there are too few. The Memory section also gives it for the last 30 days |
| `review_sample` | How many reviews `true_retention` is based on |
| `settings.kana_tiles` | かなで答える: cards that hide the word are answered by tapping kana tiles instead of self-grading |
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
   - by how the answer is given (self-graded or kana tiles), on the cards that hide the word
   - by level (when more than one level has been studied)
   - by part of speech, lowest accuracy first, with the words studied and the tricky words in each
   - by time of day
   
   A new word's first sight is left out of all of these, so they measure memory.
6. **Tricky words (苦手)**: the top 25 tricky words, most troublesome first, with the total count. Columns:
   - word, reading (– when written in kana), level, parts of speech, meaning
   - Answers: every answer given for the word
   - Misses: times it was forgotten after being learned (see FSRS terms)
   - Wrong on: every wrong answer by card type, the first learning included. W→M is word → meaning, M→J meaning → Japanese.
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
| 1–3 days | Whether new and relearned words survive the first nights. Low here means weak first learning. |
| 4–14 days | Young words. At an S of 4 days the card also turns from word → meaning to meaning → Japanese, so a drop here is often the harder card, not forgetting. Compare with the card-type table. |
| 15–59 days, 60 days or more | Mature words on long intervals. Low here means the intervals are too long for this learner. These rows fill slowly; check the answer counts. |

With a schedule that works, every row from 1–3 days on sits near `desired_retention`. The two right-hand columns give the last 30 days, to show a change.

### How the answers went

The app grades each answer by itself. The learner only says right or wrong (or the tiles decide).

- **wrong**: graded "again".
- **right but slow or with the hint**: "hard". The answer took over 2.5× the learner's usual time, or used the hint (the first kana), or a tile was taken back.
- **right**: "good".
- **right and quick**: "easy". Under half the usual time.

A large slow-or-hint share means many words are known only shakily.

### Card types follow the memory stage

The learner doesn't choose the card type. つぼみ and 咲き始め get word → meaning. 五分咲き gets meaning → Japanese. 七分咲き and 満開 get mostly the sentence cloze, with the other two mixed in. A missed word falls back only as far as its stability falls. So a learner early in their study has few meaning → Japanese answers and hardly any cloze ones: that is their stage, not a choice to avoid them.

### By how the answer is given

Counted on the cards that hide the word (meaning → Japanese and cloze), the only ones where kana tiles are used. With かなで答える off there is only the self-graded row and nothing to compare.

## Terms

### Memory stages

The app shows each word's stage as a cherry blossom opening. The stage follows the FSRS stability S:

| Stage | Reading | S |
|---|---|---|
| つぼみ | bud | just learned, still in learning steps |
| 咲き始め | starting to bloom | under 4 days |
| 五分咲き | half open | 4 to 15 days |
| 七分咲き | mostly open | 15 to 60 days |
| 満開 | full bloom | 60 days or more |

### Card types

- **word → meaning** (単語→意味): the learner sees the Japanese word and recalls its meaning. This is recognition.
- **meaning → Japanese** (意味→日本語): the learner sees the meaning and recalls the Japanese word. This is production.
- **sentence cloze** (例文穴埋め): the learner fills the word into an example sentence, with its translation shown. Also production.

### FSRS terms

- **S, stability**: days until the chance of recall falls to 90%.
- **D, difficulty**: from 1 (easy) to 10 (hard). It rises with each miss.
- **Misses (lapses)**: times a word was forgotten after it had been learned.
- **Tricky (苦手)**: a word below 七分咲き that has been missed at least twice, or missed once with D of 6.8 or more, or kept hard (D of 8 or more after 3 reviews). The ranking favours misses, then D, then low S.

### Accuracy

An answer counts as correct unless it was graded "again": a left swipe or もう一度, or in かなで答える a wrong tile or わからない. An answer that used the hint or was slow still counts as correct; it is only graded "hard".

`true_retention` is the stricter figure: only answers a day or more after the word's previous answer, so neither first sights nor same-day repeats are in it.
