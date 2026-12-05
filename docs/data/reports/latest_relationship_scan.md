# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T14:52:26.424818+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3921`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_4h` score `748.3481` n `58` status `ready` deltaP `2.0869` edge `62.3551` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `59.3161` n `58` status `ready` deltaP `63.5417` edge `4.5194` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `50.8882` n `58` status `ready` deltaP `61.6319` edge `3.8298` maxDD `0.0`
- `market_context_high->equity_24h` score `24.6318` n `58` status `ready` deltaP `32.8125` edge `1.8339` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.158` n `58` status `ready` deltaP `50.2786` edge `1.6533` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.3226` n `58` status `ready` deltaP `44.0286` edge `1.2944` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.6888` n `58` status `ready` deltaP `40.2478` edge `0.5481` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.3104` n `58` status `ready` deltaP `33.9098` edge `0.411` maxDD `-1.229`
- `market_context_high->index_24h` score `5.2767` n `58` status `ready` deltaP `33.3333` edge `0.2175` maxDD `0.0`
- `market_context_high->index_4h` score `1.9108` n `58` status `ready` deltaP `20.0115` edge `0.0535` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.7733` n `58` status `ready` deltaP `9.4363` edge `0.2888` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5131` n `58` status `ready` deltaP `8.3884` edge `0.2378` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.1054` n `58` status `ready` deltaP `11.68` edge `0.0905` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3391` n `58` status `ready` deltaP `10.5616` edge `0.0014` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0917` n `58` status `ready` deltaP `4.8782` edge `0.0049` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1777` n `58` status `ready` deltaP `4.5684` edge `0.0029` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.3814` n `58` status `ready` deltaP `7.0122` edge `-0.008` maxDD `-1.3089`
- `market_context_high->equity_1h` score `-0.4436` n `58` status `ready` deltaP `3.0818` edge `0.0264` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6603` n `58` status `ready` deltaP `11.2727` edge `0.0199` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7453` n `58` status `ready` deltaP `-15.5277` edge `-0.0437` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
