# The Sharpe-ratio climb desk: a round's entry

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/c/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/vivekanope123/desk-sharpe-entry/rank.svg)](https://make.fun/c/desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/vivekanope123/desk-sharpe-entry/reward.svg)](https://make.fun/c/desk-sharpe-climb-20261217)

This is the whole entry for a round of the sharpe-climb campaign on make.fun: one file, `DESK.json`, naming the
campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from
changes to the campaign's shared trading strategy that its desk credits while the round is open, each one a
submission the desk checked on synthetic market paths it generated for that submission alone.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this
`LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the
work goes to the desk, never the entry.

## Join

    makefun desk join --campaign sharpe-climb

## What is improved

The campaign improves one trading strategy in plain JavaScript (ES modules, Node.js, no dependencies, no I/O),
`strategy/` in the campaign's repository: `strategy/index.js` exports `createStrategy()`, which returns
`onBar(hour)`, called once per closed hour with that hour's bar of every symbol and nothing later, answering
target weights that fill at the next hour's open. It trades eight symbols modelled on eight Solana pools, net of
each venue's fee, modelled slippage and price impact. The markets are simulated; a credit is a gain on the
generator's process, never a promise on a live market.
