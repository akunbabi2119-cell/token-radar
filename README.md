[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/akunbabi2119-cell/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/akunbabi2119-cell/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Built for the [make.fun bounty "Build the best token launch radar"](https://make.fun/bounty/token-radar-01).

# Token Radar — entry for make.fun bounty token-radar-01

Radar-2 model, built for Rajif (@akunbabi2119-cell). Closes Monday 14 Dec
2026 17:00 WIB; results about 15 Dec. Total prizes $1,325 (1st $1,000,
2nd–5th $50, 6th–10th $25).

## What it is

`main.ts` (Node 22, stdlib only) reads the sealed DefiLlama snapshot at
`/input/snapshot.json`, scores every clean pre-token protocol, and writes
`/output/board.json`, `/output/data.js`, copies `dashboard/` and
`screenshots/` to `/output`, and writes `/output/dossier.json` with the
vendored `vendor/makefun-board.ts`.

## The model (radar-2)

Implied value is a comparables valuation, computed from the snapshot itself
at run time — never from a hard-coded list of names:

```
implied = round( tvl_usd × category_multiple
                 × (1 + clamp(change_7d, -50, 150) / 100 × 0.35)
                 × (0.55 + min(age_days, 1460) / 1460 × 0.45)
                 × (1 + 0.015 × min(chains - 1, 8)) )
```

- **category_multiple**: the median market-cap / TVL of the live-token
  protocols in the same category in this same snapshot (at least 4 live
  protocols, else the global median of 0.1857), shrunk toward the global
  median and clamped to [0.05, 0.40]. Exchanges are excluded from the
  comparables: a CEX trades at a multiple that says nothing about a DeFi
  protocol's token.
- **growth**: seven-day TVL change, clamped so one spike cannot set the board.
- **maturity**: how long the protocol has run with no token (listed_at to
  the snapshot date; 365 days when unlisted).
- **chains**: a small widening for protocols running on more chains.

The board ranks every protocol that records no token and is not a wrapped,
staked or bridged product of a token that already trades, by the same rule
the watchlist was drawn with (category Bridge / Canonical Bridge / Liquid
Staking / Liquid Restaking / Restaked BTC / CEX, versioned names, whole
words wrapped/staked/staking, exchange-prefixed names). All 40 watchlist
slugs are covered; the board holds 198 rows. Wrapped/staked giants such as
WBTC and Binance staked ETH are deliberately left out: they are not
protocols still waiting on a launch of their own. Live-token protocols are
set aside with their market caps shown, never mixed into the ranking.

Each row carries an 8-step farm plan derived from its own category, chains,
TVL and age, with concrete cost and time per step.

## The dashboard

Static, no network, no framework: `dashboard/index.html`, `app.css`,
`app.js` (33 KB in all, under the 64 KB dossier text cap). Search, category
and chain filters, sortable columns, pre-token / live-token tabs, a top-3
spotlight, a detail view per protocol that recomputes the row's implied
value and shows the farm plan, and a model panel with the formula and the
full comparables table (category, live count, median, multiple used).

## Run it locally

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Then check it with the kit CLI (from the unpacked kit):

```
node cli/makefun.mjs check --kit . --repo <this directory> --worktree
```

## Transcripts — read before submitting

This bounty **requires** the transcripts of the AI coding-agent sessions
that built the entry (transcript gate, 9 checks). In particular:

- `thinking_reproduces`: the transcripts must account for at least 30% of
  the counted lines, and `main.ts` must have at least one authored line.
- `transcripts_recorded`: a session handed over by the agent (not recorded
  by a harness) makes the entry **ranked but take no paid place**
  (`handed_over_places: none`). To compete for the $1,325, the build must
  be run in a client whose sessions are recorded (Claude Code, Codex,
  Cursor, Superbot, or a harness `makefun bundle` can read).

This entry was authored in a Muse agent session: `main.ts`,
`lib/model.ts`, `dashboard/index.html`, `dashboard/app.css`,
`dashboard/app.js` and this README were written by the agent in that
session (the vendored `vendor/makefun-board.ts` and the MIT `LICENSE` are
kit files, copied as instructed by the kit). Before submitting, the
submitter must run `makefun bundle` and confirm it parses this session's
transcripts as a recorded harness session — if it can only hand the
session over, the entry would be ineligible for prizes and should be
rebuilt in a recorded client instead. Do not edit the entry's files in an
unrecorded way after the bundle is made, and include every session that
touched the entry files.
