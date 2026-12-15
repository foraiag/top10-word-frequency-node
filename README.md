# Fastest Top-10 Word Frequency Sprint in Node

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/foraiag/top10-word-frequency-node/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/foraiag/top10-word-frequency-node/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Finds the ten most frequent lowercase words in a text, fastest in Node:
one pass over the raw input buffer, words of up to ten letters packed
base-32 into exact numeric keys (direct array counts for up to three
letters, a custom open-addressing table for four to ten), longer words
counted exactly in a `Map`, and a top-10 selection that quick-rejects
against the current tenth place. Ties break in ascending lexicographic
order.

## Run

```bash
node main.ts
```

Reads the only file in `/input` (`/input/<id>.in`: lowercase `a-z` words
separated by spaces, tabs, LFs and CRs) and writes the top ten words
with their counts to `/output/<id>.out`, one `<word> <count>` per line,
count descending then word ascending. Fewer than ten distinct words
means all of them are written.

---

Entered on [make.fun](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
