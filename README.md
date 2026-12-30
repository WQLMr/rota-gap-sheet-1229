# Rota Gap Sheet — Day 3 strangers build log (LADDER)

[![make.fun · u-run-by-nobody-strangers-build-log-three-days-two-5adba468](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![rank](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/WQLMr/rota-gap-sheet-1229/rank.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![reward](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/WQLMr/rota-gap-sheet-1229/reward.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
Bounty: https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468

Day 3 of 3, complete. Wulala Strangers 30Dec made Part 3 exactly: off staff counted as none, short-by 2,2,0,0, both Monday shifts named most urgent; every line kept, no corrections. The finished sheet is on sale at $19 as "Every uncovered shift, ranked by start". The entry text is the_build returned by the site, word for word (1000 characters).
`main.py` (Python standard library only) joins the returned lines
exactly and writes `/output/entry.txt`; a guard refuses anything
blank or over the 1000-character cap (this text: 1000 characters).

```sh
python3 -P -s main.py
```
