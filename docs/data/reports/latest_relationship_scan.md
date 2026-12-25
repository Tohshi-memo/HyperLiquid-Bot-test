# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T07:22:35.637488+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `11170`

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

- `market_context_high->metal_24h` score `-0.0366` n `140` status `ready` deltaP `8.9156` edge `0.0453` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3264` n `140` status `ready` deltaP `4.7477` edge `0.0052` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5028` n `140` status `ready` deltaP `1.3473` edge `-0.0011` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5628` n `140` status `ready` deltaP `9.0096` edge `-0.0013` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6628` n `140` status `ready` deltaP `-0.2994` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9626` n `140` status `ready` deltaP `0.6034` edge `0.0059` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9698` n `140` status `ready` deltaP `-1.3046` edge `-0.0091` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1503` n `140` status `ready` deltaP `-6.1764` edge `0.0014` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.233` n `140` status `ready` deltaP `-1.7356` edge `0.0056` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6609` n `140` status `ready` deltaP `-0.1816` edge `-0.0029` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.6881` n `140` status `ready` deltaP `-9.5956` edge `-0.0234` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9677` n `140` status `ready` deltaP `-5.4363` edge `-0.0297` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.6382` n `140` status `ready` deltaP `2.2081` edge `-0.1738` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.7547` n `140` status `ready` deltaP `0.6969` edge `-0.1346` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-3.7816` n `140` status `ready` deltaP `-1.7146` edge `0.0563` maxDD `-23.0422`
- `market_context_high->fx_24h` score `-3.8702` n `140` status `ready` deltaP `-0.9272` edge `-0.0145` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8495` n `140` status `ready` deltaP `-7.0274` edge `-0.0905` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0162` n `140` status `ready` deltaP `-5.1498` edge `-0.1014` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.694` n `140` status `ready` deltaP `-6.5654` edge `-0.1158` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.6807` n `140` status `ready` deltaP `-16.3469` edge `-0.9295` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
