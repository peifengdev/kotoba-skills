# Diagnosis: from the figures to the cause

Work through the three steps in order. Write nothing for the learner until step 3 is done.

## Step 1. Base figures

Derive these first. Most patterns below need them.

| Figure | How |
|---|---|
| Study-day ratio | study days ÷ days, from Activity (last 30 days) |
| Minutes per study day | Day by day: the median of the Minutes column over the days studied. This is the time the learner really has. Plan with it. |
| Answers per minute | answers ÷ minutes, last 30 days |
| Capacity | minutes per study day × answers per minute: the answers the learner gets through on a normal day |
| New words per study day | Day by day: New words, over the days studied. Also compare the first and second half: is it steady, falling, zero? |
| Review demand | Reviews due, next 7 days: the average a day. A lower bound, since missed words come back sooner. Add about 15–25% for a learner who misses that share. |
| Known already | "first sight of a new word" row: the share recalled |
| Left to learn | Level table: Not started + Learning, for `target_level` and every level below it |
| Cost of the tricky words | the Answers column of the tricky table, summed, as a share of all answers |

## Step 2. Is a difference real?

A rate measured on n answers has a margin. Before you call two figures different, check it.

- Standard error of a rate p on n answers: `SE = √(p(1−p)/n)`
- One figure against a target: real when the gap is over 2 × SE
- Two measured figures: real when the gap is over `2 × √(SE₁² + SE₂²)`

Quick guide for rates around 80–90%, as the margin (2 × SE) on one figure:

| Answers | Margin |
|---|---|
| 30 | ±13 points |
| 50 | ±10 |
| 100 | ±7 |
| 200 | ±5 |
| 500 | ±3 |
| 1,000 | ±2 |
| 2,000 | ±1.5 |

So 88% on 296 reviews against a 90% target is on target (margin ±4). 77% on 495 answers against 88% on 1,747 is a real gap (margin about ±4 for the difference). A row with under 30 answers supports no claim at all.

Say it in plain words to the learner: "too few answers to tell yet", or "that's inside the normal wobble". Don't show formulas unless asked.

## Step 3. The patterns

Check each one. For each that holds, note its size: how many words or minutes a week it touches. Then rank by size and keep the top two or three. One line may list anything else worth watching.

Each pattern gives the signal, the cause it points to, what to rule out, the action, and the figure to check next time.

### 1. New words don't stick

- **Signal:** First review of a new word under about 80%, or the 1–3 days row clearly under the target retention. The same-day row is fine.
- **Cause:** Weak first learning. The word is met once, swiped, and not yet known. Common with many new words in one sitting (see New words per study day), or new words taken at the end of a long session.
- **Rule out:** A known-already share over 50% hides this: the first-review figure is then held up by words the learner knew. Read the 1–3 days row instead.
- **Action:** New words per session down one step (20 → 10, 10 → 5). New words first, reviews after. On a new word's answer side, listen to the example and say it aloud once before swiping. Two short sessions beat one long one: the second session of the day is the first real recall.
- **Check:** First review of a new word; the 1–3 days row.

### 2. A card on the ladder is the hurdle

- **Signal:** By card type, one of pick, read or cloze sits under word → meaning beyond the margin, and the tricky words' "Wrong on" points the same way. Often the 4–14 days row (the first spelling) or the 1–3 days row (the pick and the reading, and the second try of a missed new card) falls below the rows around it. The stage counts pile up at the stage before that card.
- **Cause:** This is mostly not forgetting: the word is known one way but not yet the next. Each card asks something new:
  - **pick low:** the word is recognised alone but not from its meaning in a sentence; often a self-graded word → meaning that was kinder than the truth (pattern 11), or look-alikes of the same level.
  - **read low:** the kanji is understood but its Japanese reading isn't kept. Common for Chinese speakers (word-coaching.md, section 3), and for anyone studying with furigana on, since word → meaning cards then show the reading.
  - **cloze low:** the word can't yet be produced: its sound shape (long vowels, っ, voicing) or the form it takes in the sentence.
- **Rule out:** A report with answers from before 2.6 also has a meaning → Japanese row, and its cloze row mixes in older answers that may have been self-graded (report-format.md, "Reports in v1"); lean on the pick and read rows and on the last-30-days columns. If the card types are level and the rows from 4 days on still fall step by step, it is real fading: see pattern 3. Remember the first try of a new card counts only when right, so these accuracies are a ceiling.
- **Action:** No setting chooses the card, so the fix is the step before it.
  - pick: on word → meaning, recall the meaning in words before turning, and swipe left on anything vaguer than the card. Workflow B on the words whose "Wrong on" shows pick.
  - read: ふりがなを表示 off (設定 › 学習, or on the card) once the level's kana is secure, so word → meaning cards practise the reading; say the reading aloud before turning.
  - cloze: say the word aloud before tapping the tiles; workflow B on the words whose "Wrong on" shows cloze, with their sound shapes side by side.
- **Check:** that card's accuracy; the row of the recall table it falls in; the count at the stage before it.

### 3. Words fade over long gaps

- **Signal:** Recall falls step by step with the interval (1–3 days > 4–14 > 15–59 > 60+), beyond the margin, and card types don't explain it. `true_retention` is under `desired_retention` by more than the margin.
- **Cause:** The schedule's intervals are too long for this learner. With `memory_model: standard` the intervals come from average parameters, not from this learner's memory.
- **Action:** With 1,000 or more reviews and `memory_model: standard`: 設定 › 記憶モデル › 今すぐ作る, to fit the model to their own reviews (see pattern 14). That shortens the intervals where they forget. Only if the model is already personal, the fit left it standard, or reviews are too few: raise 目標の定着率 one step, and say what it costs (from 90% to 95%, about twice the reviews). Don't raise it when the learner is already behind on reviews.
- **Check:** `true_retention` against the target; the rows from 4 days up.

### 4. On target

- **Signal:** `true_retention` within the margin of the target, or above it.
- **Read it as:** The schedule works. Say so plainly, and don't invent a retention problem. If retention is above the target beyond the margin and the load is light, the learner has room: more new words, or the next level.

### 5. More reviews than time

- **Signal:** Review demand over about 80% of capacity. Overdue words. Day by day: review counts swing widely (30 one day, 110 the next) or new words have stopped by themselves.
- **Cause:** New words were added faster than the time available could carry. Each new word costs reviews for weeks: estimate it for this learner as all answers ÷ words studied (the Overview line gives both).
- **Action:** A number, not "slow down". Sustainable new words a day ≈ (capacity − review demand) ÷ 4, since a new word takes about four answers in its first week. If that is zero or less: no new words until the overdue count is zero, with a date for it (overdue ÷ spare capacity a day). Reviews per session to すべて or one step up, so that one sitting clears the day. If time can't grow and the backlog is large: 目標の定着率 to 85% lowers the load by roughly a third to a half, at the cost of forgetting a little more. Say both sides.
- **Check:** Overdue; reviews due a day; whether the Reviews column evens out.

### 6. Gaps

- **Signal:** Days marked – in Day by day. Look at which: the same weekday each week, a run of days, or scattered. Compare accuracy on the day after a gap with other days (only if there are enough such days to tell). A study-day ratio under about 4 days in 7 outweighs every other finding.
- **Cause:** Usually no fixed slot in the day. After a gap the due reviews pile up, the next session is long and discouraging, and the next gap follows.
- **Action:** 復習リマインダー at a fixed time (設定 › 通知): the time of day when they already study most (By time of day, the Answers column). A minimum for bad days: one review session of 10. Name the weekday that keeps being skipped.
- **Check:** Study days of the last 7; the longest streak.

### 7. The words are too easy, or too hard

- **Signal, too easy:** Known already over about 60%. The learner spends their time confirming words they know.
- **Action:** すでに知っている (the ⋯ menu on a new word's card, or a swipe in the list before the cards) sends a known word straight to 満開. Or move up a level and come back for the gaps.
- **Signal, too hard:** Known already near zero, first review low, By level shows the level below still weak (beyond the margin).
- **Action:** Finish the lower level first. Name the count left there.
- **Otherwise:** A known-already share of 20–50% is normal for a learner with some background. It does mean that Accuracy in Activity is no measure of memory. Tell them which figure to watch instead (the 1–3 and 4–14 days rows).

### 8. A few words eat the reviews

- **Signal:** Tricky words with many answers and S still under a day: 10 or more answers, 4 or more misses, S < 1. Sum the Answers of the top 25 and compare with all answers.
- **Cause:** For these words, seeing the same card again doesn't work. Something specific blocks each one: a word it is confused with, a reading that won't stay, a meaning too abstract to picture.
- **Action:** Repetition isn't the fix; a different way in is. Workflow B on exactly these words. Then 苦手特訓 (単語 › 苦手) once a day for a week, after the reviews, not more new words. The drill takes the five least firmly remembered tricky words, and it moves no schedule: these words leave the list only as their reviews go right.
- **Check:** Whether these words leave the top 25; the number of tricky words.

### 9. Words that interfere with each other

- **Signal:** In "look or sound like them": pairs where both words are on the tricky list or in last week's misses (位置 and 位; 仮定 and 課程). Same-reading pairs learned in the same weeks.
- **Cause:** Similar words learned close together compete. The learner half-knows both and recalls the wrong one.
- **Action:** Teach each pair as a contrast (workflow B). 苦手特訓 chooses its own five words and may bring both into one drill: teach the contrast first.
- **Check:** Both words' Misses stop rising.

### 10. Right, but only just

- **Signal:** In "How the answers went": right but slow or with the hint at 20% or more, or the hint on more than 1 answer in 10.
- **Cause:** Words are known shakily: recalled with effort or from the first kana. They will be the next misses. The hint is offered on the reading and spelling cards: a high hint share means the learner knows the word but not its sound.
- **Action:** No setting fixes this, and the app already gives these words shorter intervals. Hold new words steady rather than adding more, and practise the reading aloud. Don't tell the learner to stop using the hint: a hinted right answer is graded honestly as "hard".
- **Opposite signal:** right and quick over 40% with retention on target: the learner has room for more new words.

### 11. Self-grading is kinder than the app's check

- **Signal:** Word → meaning, the only self-graded card from 2.6, is high (90% or more) while the pick that follows it a day later is under it beyond the margin, and many tricky words show "Wrong on: pick". In a report with answers from before 2.6, "By how the answer is given" may also show a self-graded row above kana tiles; it compares older answers on other cards, so treat it as a hint only.
- **Cause:** Turning the card and swiping "knew it" lets near-misses through: a vague meaning, the right meaning of a look-alike, the wrong reading.
- **Action:** The rule for word → meaning: say the meaning (and the reading) before turning; anything not said exactly is a left swipe. A left swipe costs one more card today; a kind swipe costs a failed pick tomorrow.
- **Without the signal:** nothing can be compared. Don't guess.

### 12. One kind of word is weaker

- **Signal:** By part of speech: a category with 100 or more answers that sits under the others beyond the margin. Check Tricky words per Words studied in the same row.
- **Cause, by category:** verbs: transitive and intransitive pairs, and several verbs with one reading. Adverbs, expressions and conjunctions: written in kana, with nothing to picture; they need a sentence, not a translation. Affixes: no meaning outside a word.
- **Action:** Workflow B aimed at that category. 品詞を表示 on (設定 › 学習).

### 13. Time of day

- **Signal:** A block with 100 or more answers under the others beyond the margin.
- **Usually:** the blocks are within the margin of each other. Then the finding is "the time of day makes no difference for you; pick the one you can keep". Say that; it frees the learner from a worry.

### 14. The model is still the standard one

- **Signal:** `memory_model: standard` and 1,000 or more reviews.
- **Know this first:** from 1,000 reviews the app fits a personal model by itself, in the background, and keeps it only when it predicts this learner's answers better than the standard one. So `standard` with over 1,000 reviews means the fit hasn't run yet, or it ran and was no better.
- **Action:** 設定 › 記憶モデル › 今すぐ作る runs the fit now. Tell the learner both outcomes: if the model becomes personal, the intervals now follow their own memory; if it stays standard, the standard model already suits them and the cause lies elsewhere. Don't promise that retention will rise.

## Targets a week can reach

Each finding ends with a figure to compare at the next export. Choose one that can move in that time.

- All-time figures (`true_retention`, the weak-spot tables, the left columns of the recall table) carry every answer since the first day. A week adds little to them. Use them to diagnose, not as next week's target.
- For a check after a week or two, use the last-30-days figures (the retention line's "last 30 days", the recall table's right columns), counts that change quickly (overdue, tricky words, study days of the last 7, new words), and named words leaving the tricky list.
- Before you write a target, estimate how many new answers the period adds to that figure. If they can't move it beyond the margin, ask for a direction ("should not fall", "should start to rise") and set the firm check a month out.

## The week's plan

Build it from the base figures, not from an ideal learner.

- **Minutes:** the learner's own minutes per study day. Ask for more only when the exam pace needs it, and say how much.
- **Day 1:** the reviews due today, overdue included. Reviews come before new words on every day.
- **Later days:** review demand a day, then the sustainable number of new words (pattern 5), rounded to what the app offers: sessions of 5, 10, 20 or 50.
- **One day** has 苦手特訓 in place of new words when pattern 8 holds, after that day's reviews: a drill alone isn't a study day and doesn't keep the streak.
- **Settings to change:** at most three, each with where and the value.
- Show it as a table: day, reviews, new words, minutes. Seven rows, with dates from `exported_at`.

## Exam pace

1. **The date.** The JLPT is held on the first Sunday of July and of December (in some countries only one of the two). Take the next one after `exported_at` unless the learner names another, and say which you assumed. If it is under four weeks away, treat it as a review-only run-up and also give the one after.
2. **Words left:** Left to learn, from the base figures.
3. **Days to learn in:** days to the exam minus 21. A word answered right every time reaches 七分咲き (spelled once) on about day 11; with the misses of a normal learner, allow about three weeks. Words met later than that will be shaky on the day.
4. **Pace needed:** words left ÷ (days to learn in × study-day ratio) = new words per study day. Take off the known-already share, since those words cost almost nothing: needed pace × (1 − known already) is the real load.
5. **Verdict:** compare with the sustainable number from pattern 5 and with what the learner has been doing.
   - Under it: on track. Give the date they will finish.
   - Over it, by less than double: possible with more minutes. Say how many.
   - Far over it: say so kindly and plainly. Offer the two honest options: the later exam date, or the level's most useful words first.
6. All of this is an estimate. Say so once, and give the figures it rests on.

## When the data is thin

Under 7 study days or 200 answers, most tables can't carry a claim.

- Say what can be judged already: the known-already share, the first days' rhythm, the new words per day.
- Say what the next export will show, and when to make it (after about two weeks of study, when the first words have reached the spelling card and the 4–14 day reviews have come in).
- Give the habits that matter at the start: a fixed time, reviews before new words, a number of new words they can keep up for a month.
