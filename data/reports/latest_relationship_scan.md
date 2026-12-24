# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T20:37:37.081860+00:00`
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

- `market_context_high->metal_24h` score `0.2195` n `131` status `ready` deltaP `10.1675` edge `0.0583` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2166` n `140` status `ready` deltaP `6.5441` edge `0.0073` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4382` n `140` status `ready` deltaP `2.3952` edge `0.0002` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5671` n `140` status `ready` deltaP `8.6411` edge `0.0006` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6401` n `140` status `ready` deltaP `0.0` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6872` n `140` status `ready` deltaP `4.6385` edge `0.0143` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0088` n `140` status `ready` deltaP `-2.0531` edge `-0.0091` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1034` n `140` status `ready` deltaP `-5.649` edge `0.0039` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5369` n `131` status `ready` deltaP `-5.4191` edge `-0.0088` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8363` n `140` status `ready` deltaP `-2.2387` edge `-0.0038` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4418` n `140` status `ready` deltaP `-8.4582` edge `0.0006` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.5973` n `140` status `ready` deltaP `-2.8914` edge `-0.0158` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8152` n `140` status `ready` deltaP `5.7796` edge `-0.0921` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2234` n `140` status `ready` deltaP `3.8197` edge `-0.0873` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8932` n `131` status `ready` deltaP `-1.1397` edge `-0.015` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.1841` n `131` status `ready` deltaP `-2.636` edge `-0.1089` maxDD `-21.4623`
- `market_context_high->crypto_alt_1h` score `-4.5042` n `140` status `ready` deltaP `-5.231` edge `-0.0737` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.1771` n `140` status `ready` deltaP `-4.4696` edge `-0.0867` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.2765` n `131` status `ready` deltaP `-4.8266` edge `-0.1146` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.3389` n `131` status `ready` deltaP `-19.2258` edge `-1.1229` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
