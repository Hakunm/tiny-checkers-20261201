# tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=6ft1xy4k&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Hakunm/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=6ft1xy4k&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Hakunm/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=6ft1xy4k&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic 4 KB Python English draughts engine (v3) using 36-bit ghost bitboards, an `H=14 QA=64` 5-bucket Pairwise SWAR-NNUE trained on Gen-8 unbiased multi-generation self-play + exact 4-piece EGTB, split-side transposition table with TT eval refinement and depth-preferred replacement, dynamic material-aware draw contempt, PVS/LMR/RFP/IIR alpha-beta search, and calibrated deterministic node budgeting.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=6ft1xy4k&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
