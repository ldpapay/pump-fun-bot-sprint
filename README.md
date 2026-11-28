[![make.fun](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/ldpapay/pump-fun-bot-sprint/rank.svg)](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/ldpapay/pump-fun-bot-sprint/reward.svg)](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

# FlashSniper — Pump.fun Bot Sprint

A fast, filtered launch sniper that paper-trades pump.fun bonding curves on a
replay of chain data. Built for the [Pump.fun Bot Sprint: Make Bot And Win](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
bounty on make.fun.

## Idea

Almost every new pump.fun coin dumps within seconds of launch, so the bot only
ever holds a coin for a few slots. It watches each launch from its
`CreateEvent` and, inside the first 3 slots, buys a small 0.05 SOL stake only
when the opening tape looks like a real crowd instead of a bundled dump:

- at least 3 trades, with 1–2 distinct non-creator buyers (more wallets piling
  in at birth is usually the creator's own cluster waiting to dump),
- the creator's own buy is at most 2.5 SOL and the creator has not sold,
- the curve already holds at least 0.3 real SOL,
- sells do not outweigh buys.

One buy per coin, never an add.

## Exits

Whole-position and fast: take profit at +15% over cost, stop loss at −12%, a
hard 10-slot hold limit, and an immediate exit if the creator sells while the
position is held.

## Guardrails

The run must end with round trips on at least 20 distinct coins. When filled
orders or coins lag a pace prorated over the 6-hour window, the bot opens tiny
0.01 SOL probe round trips on liquid curves until it is back on pace.

## Dev-window backtest

On the kit's dev window (kit `grade-local` / offline sim): net **−0.082 SOL**,
**90 coins**, 180 fills, max drawdown **1.0%** — the filtered sniper roughly
halves the loss per trip versus buying every launch, at a quarter of the trade
count. The final window is fresh data recorded after entries close, so no
number here is a forecast.

## Layout

- `main.ts` — entrypoint, run by the grader as `node /bot/main.ts`
- `strategy.ts` — the FlashSniper strategy (all logic, deterministic)
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte

## License

MIT — see [LICENSE](LICENSE).
