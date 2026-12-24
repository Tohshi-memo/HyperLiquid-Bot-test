# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T02:07:29.384542+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10863`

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

- `market_context_high->metal_24h` score `0.2075` n `116` status `ready` deltaP `9.5546` edge `0.0707` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3854` n `141` status `ready` deltaP `1.8516` edge `-0.0017` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4472` n `141` status `ready` deltaP `3.373` edge `0.0018` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7197` n `141` status `ready` deltaP `-1.9227` edge `-0.0046` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0262` n `141` status `ready` deltaP `-0.0033` edge `0.0024` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.216` n `141` status `ready` deltaP `4.7223` edge `-0.0088` maxDD `-2.2545`
- `market_context_high->fx_4h` score `-1.718` n `141` status `ready` deltaP `-1.3157` edge `-0.0001` maxDD `-1.0771`
- `market_context_high->index_4h` score `-1.8399` n `141` status `ready` deltaP `-7.0089` edge `0.0011` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.8774` n `141` status `ready` deltaP `-5.162` edge `-0.015` maxDD `-2.2299`
- `market_context_high->index_24h` score `-1.9109` n `116` status `ready` deltaP `-10.7519` edge `-0.0212` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.945` n `141` status `ready` deltaP `5.4586` edge `-0.1066` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.512` n `141` status `ready` deltaP `2.6347` edge `-0.1164` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.5919` n `141` status `ready` deltaP `-7.6039` edge `-0.0522` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.9036` n `116` status `ready` deltaP `-1.0537` edge `-0.1082` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-4.0455` n `141` status `ready` deltaP `-9.8923` edge `-0.0131` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.3497` n `116` status `ready` deltaP `-5.6154` edge `-0.0232` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8615` n `141` status `ready` deltaP `-6.367` edge `-0.0959` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.9914` n `141` status `ready` deltaP `-8.3843` edge `-0.1205` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.3784` n `116` status `ready` deltaP `-11.2428` edge `-0.2116` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.3608` n `116` status `ready` deltaP `-22.5515` edge `-1.3046` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
