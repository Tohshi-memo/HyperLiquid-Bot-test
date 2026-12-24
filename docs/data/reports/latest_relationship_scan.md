# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T20:07:33.279576+00:00`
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

- `market_context_high->metal_24h` score `0.1842` n `129` status `ready` deltaP `9.8756` edge `0.0573` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2244` n `140` status `ready` deltaP `6.3944` edge `0.0073` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4546` n `140` status `ready` deltaP `2.0958` edge `0.0001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5861` n `140` status `ready` deltaP `8.3363` edge `0.0002` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.664` n `140` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6841` n `140` status `ready` deltaP `4.6385` edge `0.0147` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0259` n `140` status `ready` deltaP `-2.3525` edge `-0.0093` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1018` n `140` status `ready` deltaP `-5.649` edge `0.0041` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5432` n `129` status `ready` deltaP `-5.5394` edge `-0.0088` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8619` n `140` status `ready` deltaP `-2.5436` edge `-0.0039` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4223` n `140` status `ready` deltaP `-8.4582` edge `0.0031` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6309` n `140` status `ready` deltaP `-3.1908` edge `-0.0166` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8175` n `140` status `ready` deltaP `5.7796` edge `-0.0924` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2327` n `140` status `ready` deltaP `3.8197` edge `-0.0885` maxDD `-22.1134`
- `market_context_high->commodity_24h` score `-3.9128` n `129` status `ready` deltaP `-1.9259` edge `-0.1031` maxDD `-20.1894`
- `market_context_high->fx_24h` score `-3.9491` n `129` status `ready` deltaP `-1.7038` edge `-0.0159` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5234` n `140` status `ready` deltaP `-5.3807` edge `-0.0743` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.2142` n `140` status `ready` deltaP `-4.769` edge `-0.0878` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.3586` n `129` status `ready` deltaP `-5.5959` edge `-0.12` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.4894` n `129` status `ready` deltaP `-19.8846` edge `-1.1378` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
