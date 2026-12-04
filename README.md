# Sum up 3 December's world news in one image

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/officialtirmawati/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/officialtirmawati/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

Bounty: https://make.fun/bounty/news-image-20261203
Slug: `news-image-20261203`
Prize: $100 total, 50 places paid (1st $20) · Deadline: 5 Dec 2026, 07:00 WIB

## What it does

`main.py` writes one file, `$MAKEFUN_OUTPUT_DIR/entry.png` (default
`/output/entry.png`): a 1024×1024 front-page summary of Thursday 3 December
2026 — masthead with date, 4 big stories with a vector icon each, a markets
ticker, and a source line.

## The 4 stories (checked 4 Dec 2026, WIB)

1. **Tanker explodes on mine in Strait of Hormuz** — IRGC says the tanker
   hit a mine leaving via the southern route; US Treasury cuts a Pakistani
   bank's UAE branches off dollar access over Iran sanctions evasion.
   Sources: Just Security Early Edition Dec 3, FDD Dec 3 brief.
2. **Russian missile hits Kyiv shopping centre** — At least 4 killed and
   26 wounded in Obolon; Kyiv to mourn on Friday as Zelenskyy pleads for
   air defences. Sources: Just Security, Legible News Dec 3.
3. **Houthi missile intercepted over Riyadh** — Debris hits an office
   building, 4 hurt; a Houthi strike kills Syria's navy chief and 3
   officers at a naval base in Saudi Arabia. Sources: Legible News Dec 3,
   Journal of Occurrences evening brief Dec 3.
4. **Eisenkot moves to unseat Netanyahu** — Israel's PM-elect gains ground
   as allied lawmakers break ranks; coalition deadline is Sunday.
   Sources: Just Security, FDD Dec 3 brief.

Ticker: Bitcoin hits a 2-year low · Big Tech backs the NSA call to upgrade
encryption (Journal of Occurrences evening brief Dec 3).

## How it is built (determinism)

- **Pure Python stdlib only** — no Pillow, no network, no randomness, no
  clock. The PNG encoder (`zlib` + `struct`) and the 5×7 bitmap font are
  embedded in `main.py`, so it runs in the grader's bare python:3.13 image
  exactly as it runs locally.
- All news data is embedded in the file; nothing is fetched at runtime.
- Output file is chmod 0644; output dir is created if missing.

## Local checks (measured, 4 Dec 2026 ~18:45 WIB)

Run twice, exactly as the grader does (`python3 -P -s main.py`, with
`MAKEFUN_OUTPUT_DIR` pointed at two empty dirs):

| Check | Result |
|---|---|
| Run 1 hash (SHA-256) | `8661d30c5d26cdb39faf357861b269f77a360d8be4afaa5612c17b9eb5809f40` |
| Run 2 hash (SHA-256) | `8661d30c5d26cdb39faf357861b269f77a360d8be4afaa5612c17b9eb5809f40` — **identical** |
| Size | **17,319 bytes** (limit 1 MiB) |
| Dimensions | 1024×1024 |
| Format | PNG, RGB |
| Exit code | 0 both runs |

A rendered copy of the verified output is kept here as `entry.png`
(same SHA-256 as the two test runs).

## Honest weaknesses

- The image is **drawn vector art + bitmap text, not photography**. Against
  entries with real photos it looks like a newspaper front page, which is a
  deliberate style choice — but a judge that rewards photographic realism
  will rank it lower.
- The bitmap font is blocky at large sizes; headlines are readable but not
  elegant.
- Only 4 stories + a ticker; a denser page could summarise more of the day.
- No judge score can be claimed locally — the winner is decided by pairwise
  AI comparison. Criteria met: correct date, real 3 Dec 2026 stories with
  named sources, deterministic, within size/dimension limits.

## How to submit (exact steps)

1. Create a **new public GitHub repo** under `officialtirmawati`, e.g.
   `news-image-20261203`.
2. Commit these files to its root: `main.py`, `README.md`, `LICENSE` (MIT).
   (`entry.png` is generated output — do not commit it; the grader rebuilds
   it. It is kept here only as a local reference.)
   Note the commit SHA (40 chars).
3. Bundle the agent sessions that built this entry with the make.fun kit:
   `node cli/makefun.mjs bundle` (from inside the unpacked kit).
4. Submit via kit CLI before **5 Dec 2026, 07:00 WIB**.
