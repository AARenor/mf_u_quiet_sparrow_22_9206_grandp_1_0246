# Grandpa one-liner entry

[![make.fun · u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db](https://make.fun/badge/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db)
[![rank](https://make.fun/badge/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db/AARenor/mf_u_quiet_sparrow_22_9206_grandp_1_0246/rank.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db/leaderboard)
[![reward](https://make.fun/badge/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db/AARenor/mf_u_quiet_sparrow_22_9206_grandp_1_0246/reward.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db)

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` can select the destination instead:

```sh
OUTPUT_DIR=out python3 main.py
```

With neither variable set, the destination is `/output`. The program creates the destination directory when needed and prints the entry's character count to standard error.

## Output

The result is `out/entry.txt` when `out` is selected as above. The file contains UTF-8 bytes without a byte-order mark and has no trailing newline; the entry ends immediately after its final punctuation mark.
