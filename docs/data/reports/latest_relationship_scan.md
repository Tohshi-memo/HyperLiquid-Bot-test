# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T19:07:31.715549+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10189`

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

- `market_context_high->metal_24h` score `-0.2887` n `108` status `ready` deltaP `5.7871` edge `0.0322` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3898` n `126` status `ready` deltaP `1.7964` edge `-0.0017` maxDD `-0.421`
- `market_context_high->commodity_4h` score `-0.7592` n `118` status `ready` deltaP `4.7618` edge `-0.0131` maxDD `-1.6121`
- `market_context_high->metal_1h` score `-0.7839` n `126` status `ready` deltaP `-2.0506` edge `-0.0052` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-0.8185` n `118` status `ready` deltaP `3.6947` edge `0.0016` maxDD `-0.8265`
- `market_context_high->index_4h` score `-1.5466` n `118` status `ready` deltaP `-12.2675` edge `-0.0088` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.6531` n `126` status `ready` deltaP `-8.0862` edge `-0.009` maxDD `-0.9877`
- `market_context_high->commodity_1h` score `-2.0948` n `126` status `ready` deltaP `-8.072` edge `-0.0185` maxDD `-2.1804`
- `market_context_high->index_24h` score `-2.2584` n `108` status `ready` deltaP `-14.5834` edge `-0.0402` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3205` n `118` status `ready` deltaP `-5.5239` edge `-0.0226` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.1063` n `108` status `ready` deltaP `-2.0833` edge `-0.1085` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.8692` n `118` status `ready` deltaP `-17.3522` edge `-0.1223` maxDD `-12.646`
- `market_context_high->fx_24h` score `-3.9968` n `108` status `ready` deltaP `-3.125` edge `-0.0178` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0362` n `118` status `ready` deltaP `0.3591` edge `-0.2125` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.5512` n `126` status `ready` deltaP `-13.9103` edge `-0.0901` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.4224` n `126` status `ready` deltaP `-9.3884` edge `-0.1225` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.5875` n `126` status `ready` deltaP `-11.2751` edge `-0.1509` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.374` n `118` status `ready` deltaP `-4.5422` edge `-0.2328` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.283` n `108` status `ready` deltaP `-15.3935` edge `-0.4281` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.1994` n `108` status `ready` deltaP `-26.794` edge `-1.5962` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
