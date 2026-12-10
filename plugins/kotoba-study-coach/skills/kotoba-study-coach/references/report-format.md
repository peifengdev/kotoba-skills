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
| `memory_model` | `standard` uses FSRS-6 defaults. `personal` uses FSRS-6 parameters fitted to this learner, after 1,000 or more reviews |
| `desired_retention` | Target recall rate the schedule aims for: 0.85, 0.9 or 0.95 |
| `true_retention` | Measured recall on reviews at least a day after the previous one; `null` if there are too few |
| `review_sample` | How many reviews `true_retention` is based on |
| `settings.kana_tiles` | かなで答える: cards that hide the word are answered by tapping kana tiles instead of self-grading |
| `settings.furigana` | Readings shown over kanji |
| `settings.new_words_per_session` | New words per level session: 5, 10, 20 or 50 |
| `settings.reviews_per_session` | Reviews per review session: 10, 20, 30, 50, or `all` |

## Sections

1. **Instructions for the AI** (optional): the app's built-in prompt for chat AIs, in the interface language.
2. **Overview**:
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
4. **Memory and review load**:
   - the memory model
   - target vs actual retention
   - for a personal model, how its recall at 30 days compares with the standard model
   - reviews due in the next 7 and 30 days: total, average a day, busiest day. Today's figure includes anything overdue. Later days are a lower bound, because missed words come back sooner.
5. **Weak spots**: accuracy and answer counts by card type, by part of speech (lowest accuracy first, only categories with 3 or more answers) and by time of day. Card types also show the median answer time.
6. **Tricky words (苦手)**: the top 25 tricky words, most troublesome first, with the total count. Columns:
   - word, reading (– when written in kana), level, parts of speech, meaning
   - Misses, D, S and Stage (see FSRS terms)
   - Example: the app's example sentence and its translation
7. **Last 7 days**: words missed (most misses first, at most 15) and words that first reached 満開 (at most 15).
8. A footer with a link to this skill.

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
- **sentence cloze** (例文穴埋め): the learner fills the word into an example sentence, with its translation shown.

Which card type a word gets depends on how firmly it is remembered. Newer words mostly get word → meaning.

### FSRS terms

- **S, stability**: days until the chance of recall falls to 90%.
- **D, difficulty**: from 1 (easy) to 10 (hard). It rises with each miss.
- **Misses (lapses)**: times a word was forgotten after it had been learned.
- **Tricky (苦手)**: a word below 七分咲き that has been missed at least twice, or missed once with D of 6.8 or more, or kept hard (D of 8 or more after 3 reviews). The ranking favours misses, then D, then low S.

### Accuracy

An answer counts as correct unless it was graded "again": a left swipe or もう一度, or in かなで答える a wrong tile or わからない. An answer that used the hint or was slow still counts as correct; it is only graded "hard".
