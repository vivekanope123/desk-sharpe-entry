# Sharpe-ratio climb desk entry — 24 December 2026 round

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/c/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/vivekanope123/desk-sharpe-entry/rank.svg)](https://make.fun/c/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/vivekanope123/desk-sharpe-entry/reward.svg)](https://make.fun/c/desk-sharpe-climb-20261224)

This repository is the entry joining the 168-hour round opened Thursday
24 December 2026 of the sharpe-climb campaign on make.fun. The entry itself
is a single file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

Beside it sit only this README, the root `LICENSE`, and make.fun's own
`.makefun/` owner file. No strategy code lives here — the work happens on
the desk, against the campaign repository's shared `strategy/`.

## How points are earned

The campaign improves one shared trading strategy over eight symbols
modelled on eight Solana pools, hourly bars, net of venue fees, modelled
slippage, and price impact. Each change is one submission touching only
`strategy/**/*.js` and `docs/changes/*.md`. The desk generates 256 fresh
synthetic market paths for that submission alone, runs the change and the
current head on every path, and credits the change only if a paired
statistical test shows it raises the Sharpe ratio over the head by more
than the margin, with exposure floors and a double-cost check. The first
valid submission of a change takes its points, weighted by gain class;
the accounts with the most credited points in this round share $250 over
50 places. The markets are simulated: a credit is a gain on the house
generator's process, never a claim about a live market.

## Join

    makefun desk join --campaign sharpe-climb

At this round's open the campaign head stood at eight settled changes;
each new change is judged against whatever head is current when it is
sent, so a change is only worth sending once it has been verified
against that head locally — a refused check shrinks the account's check
allowance for a while.
