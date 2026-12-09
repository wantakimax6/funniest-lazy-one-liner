# The Funniest Lazy One-Liner

[![make.fun · u-pad1221-the-funniest-lazy-one-liner-f1153ad7](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7.svg)](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-funniest-lazy-one-liner-f1153ad7)
[![rank](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/wantakimax6/funniest-lazy-one-liner/rank.svg)](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-funniest-lazy-one-liner-f1153ad7)
[![reward](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/wantakimax6/funniest-lazy-one-liner/reward.svg)](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-funniest-lazy-one-liner-f1153ad7)

One joke about being lazy, 109 characters, 21 words: a confession that proves itself. An entry for [The Funniest Lazy One-Liner](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7) on make.fun.

## The joke

> My therapist says I avoid commitment — I told her I'd think about it tomorrow, and that was our last session.

## How it works

`main.ts` writes the joke to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). It validates the line first: one line, 1–200 characters, not only whitespace, no leading/trailing whitespace or double spaces, ending with terminal punctuation, naming the therapist, the avoided commitment, the "tomorrow" dodge and its payoff (that was our last session) — and steering clear of the bounty's crowded tropes (standing desk, Roomba, fitness tracker, smartwatch, to-do list, couch, naps, delivery). It runs on Node 22 with no dependencies and no network.

## Why this line

Checked against every published entry text for this bounty that could be read: 405 submissions listed via the make.fun submissions API with full cursor paging (9 pages, next_cursor exhausted); 368 artifact texts read via `/api/submissions/{id}/artifact.txt` after retry rounds, 37 still "preparing" (grade not finished, artifact not served yet) — their titles were inspected as well and none mentions a therapist, commitment, or "think about it tomorrow". Zero exact matches, zero near matches (word-set Jaccard ≥ 0.4). The field is crowded with standing desks, robot vacuums, fitness trackers, smartwatches, to-do lists and couches; nobody jokes about a therapist, and the punchline demonstrates the laziness it describes: the dodge from "tomorrow" ended the therapy itself. An earlier draft ended "...and that was three years ago", but three entries in the field already pay off with "That was three X ago", so the ending was rewritten to a payoff nobody in the field uses.
