# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T13:07:40.664681+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10361`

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

- `market_context_high->unknown_24h` score `844.2455` n `31` status `ready` deltaP `3.2986` edge `70.3318` maxDD `0.0`
- `news_risk_high->unknown_24h` score `166.9559` n `49` status `ready` deltaP `3.2986` edge `13.891` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.2955` n `49` status `ready` deltaP `44.2248` edge `6.5081` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8754` n `49` status `ready` deltaP `39.0625` edge `5.4792` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1738` n `31` status `ready` deltaP `35.8367` edge `2.2826` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.516` n `31` status `ready` deltaP `46.1806` edge `2.1518` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8723` n `31` status `ready` deltaP `52.439` edge `1.4731` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.3114` n `31` status `ready` deltaP `14.8633` edge `1.6735` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.2774` n `49` status `ready` deltaP `40.0582` edge `1.1066` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.707` n `49` status `ready` deltaP `32.0308` edge `0.9822` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.4395` n `49` status `ready` deltaP `28.6772` edge `0.7584` maxDD `-3.0365`
- `news_risk_high->unknown_1h` score `9.9813` n `49` status `ready` deltaP `1.5672` edge `0.8367` maxDD `-0.5632`
- `market_context_high->crypto_alt_4h` score `9.8722` n `31` status `ready` deltaP `29.7306` edge `0.6752` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.0275` n `49` status `ready` deltaP `40.6569` edge `0.3635` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3081` n `49` status `ready` deltaP `45.3089` edge `0.1545` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0716` n `49` status `ready` deltaP `47.7856` edge `0.1083` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.4987` n `31` status `ready` deltaP `15.564` edge `0.2998` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1846` n `49` status `ready` deltaP `44.8606` edge `0.0686` maxDD `-0.183`
- `market_context_high->index_24h` score `3.3241` n `31` status `ready` deltaP `27.6657` edge `0.1313` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3469` n `49` status `ready` deltaP `29.9216` edge `0.0142` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
