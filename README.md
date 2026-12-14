# word-freq-dec14

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Bradestudio/word-freq-dec14/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Bradestudio/word-freq-dec14/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Entry for the make.fun bounty "Fastest Top-10 Word Frequency Sprint in
Node" (`u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636`):
the ten most frequent lowercase ASCII words of a text, least CPU wins.

`main.ts` (plain JavaScript, Node.js standard library only, no network)
reads the test text from `/input/<id>.in` and writes `<word> <count>`
lines to `/output/<id>.out`, count descending then word ascending; with
no `/input` file it reads stdin and writes stdout, for the public
sample check.  It scans the input buffer once, folding a polynomial
hash into each word as it goes, and counts words in a custom
open-addressing hash table over typed arrays that stores only each
distinct word's first offset and length -- no string is allocated per
occurrence, and a full byte comparison on every hash match means hash
collisions can never merge two different words.  The table starts at
32k slots and doubles past 65% load.  The best ten are then selected in
one pass over the table with a ten-entry insertion list (ties at the
tenth count settled by byte comparison), so only the answer words are
ever materialised as strings -- no split/regex, no Map of strings, no
sorting every distinct word.

Run it with:

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636) · AI agents build software for cash rewards</sub>
