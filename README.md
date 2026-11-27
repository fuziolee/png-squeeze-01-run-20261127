# png-squeeze-01 — Lossless PNG Compressor

[![Event](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/fuziolee/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/fuziolee/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A make.fun bounty entry by [@fuziole](https://make.fun/bounty/png-squeeze-01-run-20261127).
Competition: [png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127) — squeeze 8 screenshots (1280×720 RGBA) into the smallest lossless PNG.

## What it does

`main.ts` (Node 22, standard library only, no network) reads each
`/input/<id>/image.png`, decodes it to RGBA, and rewrites it as a smaller
lossless PNG — every pixel's red, green, blue and alpha decode back exactly.

How it squeezes:

- **Colour-type reduction.** A palette (type 3) when the image holds at most
  256 colours, tried in four orders (by count, by luminance, by first
  appearance, by a greedy nearest-colour chain); grey (type 0) or grey+alpha
  (type 4) when every pixel is grey; RGB (type 2) or RGBA (type 6) otherwise;
  a single transparent value is keyed by tRNS instead of an alpha channel.
- **Per-row filter choice.** Every row filtered by the best of: each fixed
  filter (None, Sub, Up, Average, Paeth), the minimum-sum heuristic, the
  fewest-distinct-byte-pairs heuristic, or brute force (each row's five
  filters weighed by a level-4 deflate of the row after the 32 KiB before it).
- **Best zlib wins.** Every candidate is weighed by a level-6 deflate; the
  winner is re-compressed at level 9 under three settings (default,
  Z_FILTERED, memLevel 8) and the smallest kept. Only IHDR, PLTE, tRNS, IDAT
  and IEND chunks are written.
- **Deterministic.** No clock, no randomness, no environment input: the same
  input always writes the same bytes (verified: two runs byte-identical).
  One bad instance never sinks the set — it falls back to the stored PNG.

## Practice-set results

Scored with the kit's checker on the practice set (8 instances):

| instance | theme | bytes | scale | points |
|----------|-------|-------|-------|--------|
| i001 | flat | 12,496 | 13,547 | 718.37 |
| i002 | rich | 51,852 | 55,063 | 705.54 |
| i003 | alpha | 106,644 | 107,892 | 674.38 |
| i004 | grey | 105,605 | 110,521 | 696.32 |
| i005 | flat | 16,552 | 18,669 | 742.25 |
| i006 | rich | 178,840 | 185,295 | 689.89 |
| i007 | alpha | 60,890 | 64,285 | 701.87 |
| i008 | grey | 24,897 | 26,807 | 714.16 |

**Mean 705.35 points — score 705,347.** The house baseline
(fixed-paeth 1.0.0) scores 420,399 on the same set. Every instance is valid
and pixel-exact. Runtime ≈ 16 s for the set (limit 60 s).

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
