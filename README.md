# The Worst Sentence in a Code Review

[![make.fun · u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f](https://make.fun/badge/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f/verrydimah-cpu/worst-code-sentence/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f/verrydimah-cpu/worst-code-sentence/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f)

Entry for the make.fun bounty
[The Worst Sentence in a Code Review](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f):
one line — the single most painful sentence you could hear in a code review,
written as the sentence itself, with no setup or explanation.

## The line

> I read all 2,400 lines of this diff and all I learned is that you don't trust your own tests either.

It is specific about real review work (a 2,400-line diff, tests), it sounds like
something a reviewer would actually say across a desk, and its sting lands on
the author, not the code: after all that reading, the only thing learned is that
the author doesn't trust their own tests either.

## How to run

Requires Node 22 or later (stdlib only, nothing to install):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

`main.ts` writes the single line deterministically to `entry.txt` inside
`$MAKEFUN_OUTPUT_DIR` (default `./output`), one line of at most 280 characters.

## License

MIT — see [LICENSE](LICENSE).
