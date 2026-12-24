# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T19:07:28.771918+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10529`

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

- `market_context_high->metal_24h` score `0.0642` n `125` status `ready` deltaP `9.2306` edge `0.0516` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2267` n `140` status `ready` deltaP `6.3944` edge `0.007` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4709` n `140` status `ready` deltaP `1.7964` edge `0.0` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6287` n `140` status `ready` deltaP `7.7265` edge `-0.0012` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.6731` n `140` status `ready` deltaP `4.7909` edge `0.0151` maxDD `-2.3332`
- `market_context_high->fx_1h` score `-0.7155` n `140` status `ready` deltaP `-0.8982` edge `-0.0025` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0609` n `140` status `ready` deltaP `-2.9513` edge `-0.0098` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1026` n `140` status `ready` deltaP `-5.649` edge `0.004` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.6268` n `125` status `ready` deltaP `-7.0278` edge `-0.0096` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9142` n `140` status `ready` deltaP `-3.1533` edge `-0.0042` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4028` n `140` status `ready` deltaP `-8.4582` edge `0.0056` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.662` n `140` status `ready` deltaP `-3.4902` edge `-0.0172` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8557` n `140` status `ready` deltaP `5.7796` edge `-0.0973` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2764` n `140` status `ready` deltaP `3.8197` edge `-0.0941` maxDD `-22.1134`
- `market_context_high->commodity_24h` score `-3.4617` n `125` status `ready` deltaP `-1.1319` edge `-0.0942` maxDD `-18.0317`
- `market_context_high->fx_24h` score `-4.0764` n `125` status `ready` deltaP `-2.9194` edge `-0.0184` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5582` n `140` status `ready` deltaP `-5.5304` edge `-0.0762` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.231` n `140` status `ready` deltaP `-4.769` edge `-0.0892` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.5828` n `125` status `ready` deltaP `-7.2083` edge `-0.138` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.841` n `125` status `ready` deltaP `-21.4722` edge `-1.1723` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
