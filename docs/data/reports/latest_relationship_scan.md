# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T08:52:33.092942+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8682`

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

- `market_context_high->equity_24h` score `4.7108` n `72` status `ready` deltaP `17.0139` edge `0.2988` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.6376` n `72` status `ready` deltaP `30.5556` edge `0.0161` maxDD `0.0`
- `market_context_high->index_24h` score `0.9548` n `72` status `ready` deltaP `14.4097` edge `0.0362` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3095` n `92` status `ready` deltaP `9.5157` edge `0.0003` maxDD `-0.2578`
- `market_context_high->fx_24h` score `0.1215` n `72` status `ready` deltaP `9.5486` edge `-0.0046` maxDD `-0.8113`
- `market_context_high->commodity_1h` score `-0.4034` n `92` status `ready` deltaP `-1.9461` edge `0.0075` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5886` n `92` status `ready` deltaP `-1.4254` edge `-0.0077` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6503` n `92` status `ready` deltaP `-3.9703` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8917` n `92` status `ready` deltaP `-4.5002` edge `-0.0107` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9299` n `92` status `ready` deltaP `-0.6893` edge `-0.0061` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9941` n `72` status `ready` deltaP `3.2986` edge `-0.0447` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5089` n `92` status `ready` deltaP `-15.065` edge `0.0415` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9422` n `92` status `ready` deltaP `-10.4851` edge `-0.0043` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9705` n `92` status `ready` deltaP `-4.328` edge `-0.0201` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.0365` n `92` status `ready` deltaP `-3.8922` edge `-0.0507` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.322` n `92` status `ready` deltaP `-8.6957` edge `-0.0409` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.0424` n `92` status `ready` deltaP `2.0347` edge `0.0735` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5675` n `92` status `ready` deltaP `-13.3494` edge `-0.1186` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1993` n `92` status `ready` deltaP `-13.6003` edge `-0.2894` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.466` n `72` status `ready` deltaP `-24.1319` edge `-0.2918` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
