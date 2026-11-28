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
`CreateEvent` and, inside the first 3 slots, buys a small 0.03 SOL stake only
when the opening tape looks like a real crowd instead of a bundled dump:

- at least 3 trades, with exactly 1 distinct non-creator buyer (a lone early
  buyer plus the creator is the cleanest birth tape on the dev window —
  2-buyer births dump harder),
- the creator's own buy is at most 2.5 SOL and the creator has not sold,
- the curve already holds at least 0.3 real SOL,
- sells do not outweigh buys.

One buy per coin, never an add.

## Exits

Whole-position: take profit at +40% over cost (let the rare runner pay for the
many small losers), stop loss at −20%, a hard 20-slot hold limit, and an
immediate exit if the creator sells while the position is held.

## Guardrails

The run must end with round trips on at least 20 distinct coins. When filled
orders or coins lag a pace prorated over the 6-hour window, the bot opens tiny
0.01 SOL probe round trips on liquid curves until it is back on pace.

## Dev-window backtest

On the kit's dev window (kit `grade-local` / offline sim): net **−0.0085 SOL**,
**38 coins**, 76 fills, max drawdown **0.25%** — the v2 filter (exactly 1 early
buyer, TP +40%, SL −20%, 20-slot hold) cuts the v1 net loss (−0.082 SOL, 90
coins) roughly tenfold by trading far fewer, cleaner births. The final window
is fresh data recorded after entries close, so no number here is a forecast.

## Layout

- `main.ts` — entrypoint, run by the grader as `node /bot/main.ts`
- `strategy.ts` — the FlashSniper strategy (all logic, deterministic)
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte

## License

MIT — see [LICENSE](LICENSE).
