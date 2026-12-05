# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T10:07:27.798256+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4048`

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

- `market_context_high->unknown_4h` score `474.4443` n `74` status `ready` deltaP `2.4596` edge `39.5273` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `43.2497` n `74` status `ready` deltaP `46.1102` edge `3.5039` maxDD `-12.5725`
- `market_context_high->crypto_alt_24h` score `18.5528` n `74` status `ready` deltaP `40.0103` edge `2.5907` maxDD `-32.9761`
- `market_context_high->crypto_major_4h` score `18.539` n `74` status `ready` deltaP `43.2556` edge `1.3152` maxDD `-3.3591`
- `market_context_high->equity_24h` score `18.0746` n `74` status `ready` deltaP `27.1584` edge `1.3357` maxDD `-0.1763`
- `market_context_high->commodity_24h` score `7.542` n `74` status `ready` deltaP `41.4227` edge `0.4447` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `6.1185` n `74` status `ready` deltaP `25.0165` edge `0.8854` maxDD `-15.42`
- `market_context_high->index_24h` score `4.432` n `74` status `ready` deltaP `30.0347` edge `0.1691` maxDD `0.0`
- `market_context_high->equity_4h` score `3.6173` n `74` status `ready` deltaP `17.444` edge `0.2633` maxDD `-1.919`
- `market_context_high->crypto_major_1h` score `1.4321` n `74` status `ready` deltaP `10.6449` edge `0.237` maxDD `-7.2824`
- `market_context_high->fx_1h` score `0.7352` n `74` status `ready` deltaP `13.202` edge `0.0016` maxDD `-0.2674`
- `market_context_high->crypto_alt_1h` score `0.455` n `74` status `ready` deltaP `1.4848` edge `0.1708` maxDD `-7.1228`
- `market_context_high->index_4h` score `0.4541` n `74` status `ready` deltaP `6.6125` edge `0.0381` maxDD `-0.214`
- `market_context_high->commodity_4h` score `0.2962` n `74` status `ready` deltaP `4.9398` edge `0.068` maxDD `-1.0997`
- `market_context_high->fx_4h` score `0.0315` n `74` status `ready` deltaP `11.6348` edge `-0.003` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.101` n `74` status `ready` deltaP `6.1499` edge `0.0022` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.2509` n `74` status `ready` deltaP `1.5132` edge `0.0028` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.6703` n `74` status `ready` deltaP `13.9123` edge `0.0311` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.6935` n `74` status `ready` deltaP `-1.6345` edge `0.0059` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.8715` n `74` status `ready` deltaP `-11.2559` edge `-0.0184` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
