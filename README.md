# PNG Squeeze — smallest lossless PNG for screenshots

A single-file Node program (`main.ts`, stdlib only) that re-compresses 1280×720 RGBA
screenshots losslessly into the smallest PNG it can: palette / grey / RGB / RGBA form
reduction with tRNS keys, per-row PNG filter selection (fixed, minimum-sum and
fewest-pairs heuristics), and zlib level 9. Deterministic: the same input always
writes the same bytes. Run `node main.ts` with `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`
set (defaults `/input` / `/output`); it writes `<id>/image.png` for every instance.

[![make.fun entry](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/sanschiko3-dotcom/png-squeeze-01-run-20261127-v1/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/sanschiko3-dotcom/png-squeeze-01-run-20261127-v1/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

[View the make.fun bounty](https://make.fun/bounty/png-squeeze-01-run-20261127).
