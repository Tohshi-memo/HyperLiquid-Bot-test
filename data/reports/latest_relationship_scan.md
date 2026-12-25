# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T08:22:33.978975+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `market_context_high->metal_24h` score `0.032` n `140` status `ready` deltaP `9.6088` edge `0.0464` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3443` n `140` status `ready` deltaP `4.4483` edge `0.0049` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4701` n `140` status `ready` deltaP `1.9461` edge `-0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6054` n `140` status `ready` deltaP `8.4008` edge `-0.0027` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6748` n `140` status `ready` deltaP `-0.4491` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-0.9963` n `140` status `ready` deltaP `-1.7537` edge `-0.0095` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0044` n `140` status `ready` deltaP `-0.0055` edge `0.0046` maxDD `-2.3332`
- `market_context_high->index_4h` score `-1.1124` n `140` status `ready` deltaP `-5.5676` edge `0.0022` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.1783` n `140` status `ready` deltaP `-1.0424` edge `0.008` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6561` n `140` status `ready` deltaP `-0.1816` edge `-0.0025` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.6183` n `140` status `ready` deltaP `-8.9868` edge `-0.0185` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9018` n `140` status `ready` deltaP `-4.8375` edge `-0.0282` maxDD `-9.1761`
- `market_context_high->equity_24h` score `-3.5952` n `140` status `ready` deltaP `-1.7146` edge `0.0802` maxDD `-23.0422`
- `market_context_high->crypto_major_4h` score `-3.7032` n `140` status `ready` deltaP `1.7515` edge `-0.1791` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.8308` n `140` status `ready` deltaP `0.0881` edge `-0.1403` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8991` n `140` status `ready` deltaP `-1.2738` edge `-0.0146` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8783` n `140` status `ready` deltaP `-7.1771` edge `-0.0919` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.003` n `140` status `ready` deltaP `-5.1498` edge `-0.0997` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.7083` n `140` status `ready` deltaP `-6.7151` edge `-0.116` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.4872` n `140` status `ready` deltaP `-16.3469` edge `-0.9047` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
