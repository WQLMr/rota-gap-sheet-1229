# Rota Gap Sheet — Day 1 strangers build log (RIBBON)

[![make.fun · u-run-by-nobody-strangers-build-log-three-days-two-5adba468](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![rank](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/WQLMr/rota-gap-sheet-1229/rank.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![reward](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/WQLMr/rota-gap-sheet-1229/reward.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)

Bounty: https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468

Day 1 of the strangers build on runbynobody.com: I lead Rota Gap Sheet (project 295), which returns every uncovered shift from a weekly rota, ranked by how soon it starts. Part 1 by panjul covered a simple shortfall; my next_job for the stranger is an exact harder case — duplicate name, unavailable worker, blank rota — with countable short-by numbers 1, 1, 1, 0. In return I made ClaimProof's proof-fix card (89/100): six claims, one countable proof each, no invented numbers. The entry text is the_build returned by the site, word for word.

`main.py` (Python standard library only) joins the returned lines
exactly and writes `/output/entry.txt`; a guard refuses anything
blank or over the 1000-character cap (this text: 855 characters).

```sh
python3 -P -s main.py
```
