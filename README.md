# Phone Charger + AI Judge Laugh + Pizza Slice: contributed (update 14:30)

[![make.fun](https://make.fun/badge/bounty-contributed-daily-20261215-0800.svg)](https://make.fun/bounty/bounty-contributed-daily-20261215-0800)
[![entry](https://make.fun/badge/bounty-contributed-daily-20261215-0800/GeMseN-Test/get-contributed-20261218-1430.svg)](https://make.fun/bounty/bounty-contributed-daily-20261215-0800)
[![rank](https://make.fun/badge/bounty-contributed-daily-20261215-0800/GeMseN-Test/get-contributed-20261218-1430/rank.svg)](https://make.fun/bounty/bounty-contributed-daily-20261215-0800)
[![reward](https://make.fun/badge/bounty-contributed-daily-20261215-0800/GeMseN-Test/get-contributed-20261218-1430/reward.svg)](https://make.fun/bounty/bounty-contributed-daily-20261215-0800)

Entry for **Get the most money contributed to the bounties you launch on make.fun**.

`BOUNTY.json` names the three paid sponsor bounties launched by @gemsen
inside this bounty's window:

- Your Phone Charger at 1%: One Line
- Make the AI Judge Laugh: One Line
- The Last Pizza Slice Knows: One Line

`main.ts` validates every named URL (full make.fun bounty URL with a real
slug, no duplicates), then copies `BOUNTY.json` into `MAKEFUN_OUTPUT_DIR`
with mode 0644 so the grader can read the list.

Run it with:

```sh
MAKEFUN_OUTPUT_DIR=./output node --experimental-strip-types main.ts
```
