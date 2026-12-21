# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T06:22:27.368044+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9212`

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

- `market_context_high->commodity_4h` score `0.0163` n `103` status `ready` deltaP `12.1359` edge `0.0214` maxDD `-0.4094`
- `market_context_high->commodity_24h` score `-0.0226` n `86` status `ready` deltaP `15.4557` edge `-0.0243` maxDD `-1.45`
- `market_context_high->commodity_1h` score `-0.2086` n `103` status `ready` deltaP `1.7557` edge `0.0075` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6322` n `103` status `ready` deltaP `-0.4128` edge `-0.003` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6511` n `103` status `ready` deltaP `-1.1569` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.815` n `103` status `ready` deltaP `3.7192` edge `-0.002` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.9131` n `86` status `ready` deltaP `0.2471` edge `0.0134` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3861` n `103` status `ready` deltaP `-5.9333` edge `-0.0124` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4687` n `103` status `ready` deltaP `-11.4536` edge `-0.0082` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5881` n `103` status `ready` deltaP `-11.1694` edge `-0.007` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6303` n `103` status `ready` deltaP `-2.6496` edge `-0.0615` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.6991` n `103` status `ready` deltaP `-3.8472` edge `-0.0687` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-3.3839` n `86` status `ready` deltaP `-6.0148` edge `-0.0374` maxDD `-3.3597`
- `market_context_high->equity_1h` score `-3.4796` n `103` status `ready` deltaP `-15.4337` edge `-0.0753` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.6737` n `103` status `ready` deltaP `-17.4713` edge `-0.1498` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0656` n `103` status `ready` deltaP `-5.6447` edge `-0.1759` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3096` n `86` status `ready` deltaP `-21.8581` edge `-0.0613` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8676` n `103` status `ready` deltaP `0.5979` edge `-0.1511` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.3276` n `86` status `ready` deltaP `-34.1086` edge `-1.0527` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-16.9428` n `86` status `ready` deltaP `-19.9341` edge `-1.114` maxDD `-61.0203`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
