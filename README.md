# took-the-hint

[![make.fun · u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d](https://make.fun/badge/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d.svg)](https://make.fun/bounty/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d)
[![rank](https://make.fun/badge/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d/GGOY123/took-the-hint/rank.svg)](https://make.fun/bounty/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d)
[![reward](https://make.fun/badge/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d/GGOY123/took-the-hint/reward.svg)](https://make.fun/bounty/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d)

The funniest one-line excuse a phone battery could give for
dying at 12 percent. This program writes that entry to
`/output/entry.txt` for pairwise judging: wit first,
punchiness close behind, in the battery's own smug voice.

## Output

```text
I quit at twelve because twelve is the tip you leave when the service was terrible. I am the service.
```

101 characters. Twelve percent is not zero, it is a signal -
the tip you leave when you are mad at the waiter - and the
battery takes the hint and leaves.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the twelve-percent moment before writing, and fails
loudly rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
