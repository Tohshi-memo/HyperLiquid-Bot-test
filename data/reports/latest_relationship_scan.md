# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T20:37:36.832195+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8516`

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

- `market_context_high->unknown_4h` score `19.9771` n `92` status `ready` deltaP `1.7895` edge `1.6595` maxDD `-0.2001`
- `market_context_high->equity_24h` score `3.1186` n `80` status `ready` deltaP `14.1667` edge `0.1851` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.7422` n `80` status `ready` deltaP `29.6875` edge `0.0306` maxDD `0.0`
- `market_context_high->index_24h` score `0.7618` n `80` status `ready` deltaP `11.5625` edge `0.0391` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2826` n `101` status `ready` deltaP `9.0724` edge `-0.0002` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.1533` n `80` status `ready` deltaP `9.0972` edge `0.0083` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6722` n `101` status `ready` deltaP `-4.7207` edge `-0.0035` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6827` n `92` status `ready` deltaP `-2.671` edge `0.0039` maxDD `-0.5561`
- `market_context_high->metal_1h` score `-0.7674` n `101` status `ready` deltaP `-4.8467` edge `-0.0057` maxDD `-0.8294`
- `market_context_high->fx_4h` score `-0.9635` n `92` status `ready` deltaP `-0.6893` edge `-0.0089` maxDD `-1.3434`
- `market_context_high->commodity_1h` score `-1.0706` n `101` status `ready` deltaP `-4.2716` edge `-0.0046` maxDD `-1.1581`
- `market_context_high->equity_4h` score `-1.3778` n `92` status `ready` deltaP `-4.4804` edge `0.0569` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.391` n `80` status `ready` deltaP `1.6667` edge `-0.0847` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5328` n `92` status `ready` deltaP `-14.7601` edge `0.0364` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.85` n `92` status `ready` deltaP `-10.3327` edge `0.0065` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0604` n `101` status `ready` deltaP `-6.1258` edge `-0.0378` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.5977` n `92` status `ready` deltaP `4.0164` edge `0.1173` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.9483` n `101` status `ready` deltaP `-11.9849` edge `-0.0503` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.7074` n `101` status `ready` deltaP `-15.3228` edge `-0.1171` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.108` n `92` status `ready` deltaP `-13.6003` edge `-0.2777` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
