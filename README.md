# Fastest Run-Length Decoder in Python 3.13

[![make.fun · u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/chipgaodn/rledec-dec24/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/chipgaodn/rledec-dec24/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

A fast run-length decoder in pure Python 3.13 (stdlib only, no `re` import).
It splits the counts out by translating letters to spaces, extracts the
letters by deleting digits, then joins each single-letter `bytes` repeated
its count — all in bytes, with no text decoding.

Bounty: https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8

## Run

The program reads the single `<id>.in` file in the input directory
(`MAKEFUN_INPUT_DIR`, falling back to `/input`) and writes the decoded
string plus one LF to `<id>.out` in the output directory
(`MAKEFUN_OUTPUT_DIR`, falling back to `/output`):

```sh
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output python3 -P -s main.py
```

Input is one line of letter/count pairs (e.g. `a3b2c1`), output is the
decoded string followed by a single newline (e.g. `aaabbc`).
