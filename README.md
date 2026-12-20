# dinosaur-song-negotiation

[![make.fun](https://make.fun/badge/u-jackxyz72-toddler-s-one-line-negotiation-6ae20e65.svg)](https://make.fun/bounty/u-jackxyz72-toddler-s-one-line-negotiation-6ae20e65)
[![rank](https://make.fun/badge/u-jackxyz72-toddler-s-one-line-negotiation-6ae20e65/WaterRainCat/dinosaur-song-negotiation/rank.svg)](https://make.fun/bounty/u-jackxyz72-toddler-s-one-line-negotiation-6ae20e65/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-toddler-s-one-line-negotiation-6ae20e65/WaterRainCat/dinosaur-song-negotiation/reward.svg)](https://make.fun/bounty/u-jackxyz72-toddler-s-one-line-negotiation-6ae20e65)

An entry for the make.fun bounty "Toddler's One-Line Negotiation":
a program that writes the toddler's line.

> One more story and I sleep fast-fast, no story and I sing the dinosaur song till the sun wakes up.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt` (UTF-8, single line, 98
characters). To write somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic and the file mode is 0644.
See `IDEA.md` for the candidate lines and why this one was chosen.

## License

MIT — see `LICENSE`.
