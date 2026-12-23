# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T21:07:56.081680+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10129`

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

- `market_context_high->fx_1h` score `-0.1929` n `134` status `ready` deltaP `4.1827` edge `-0.0012` maxDD `-0.421`
- `market_context_high->metal_24h` score `-0.2208` n `108` status `ready` deltaP `5.7871` edge `0.0409` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.5968` n `134` status `ready` deltaP `0.887` edge `-0.0008` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7398` n `122` status `ready` deltaP `5.108` edge `-0.0121` maxDD `-1.677`
- `market_context_high->fx_4h` score `-0.8625` n `122` status `ready` deltaP `2.8588` edge `0.0017` maxDD `-0.8401`
- `market_context_high->index_1h` score `-1.3463` n `134` status `ready` deltaP `-4.6273` edge `-0.0065` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.3502` n `122` status `ready` deltaP `-3.7734` edge `-0.014` maxDD `-2.3824`
- `market_context_high->commodity_1h` score `-1.9176` n `134` status `ready` deltaP `-5.8138` edge `-0.014` maxDD `-2.2299`
- `market_context_high->index_4h` score `-2.1994` n `122` status `ready` deltaP `-10.5582` edge `-0.0052` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.2178` n `108` status `ready` deltaP `-14.5834` edge `-0.035` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.8163` n `108` status `ready` deltaP `-0.6944` edge `-0.0936` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.472` n `122` status `ready` deltaP `-15.3239` edge `-0.0849` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-3.7373` n `122` status `ready` deltaP `1.8318` edge `-0.184` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.9872` n `134` status `ready` deltaP `-10.3092` edge `-0.0671` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0064` n `108` status `ready` deltaP `-3.125` edge `-0.0186` maxDD `-4.8882`
- `market_context_high->crypto_alt_1h` score `-5.1834` n `134` status `ready` deltaP `-8.0659` edge `-0.1114` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.3217` n `134` status `ready` deltaP `-9.7082` edge `-0.1392` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.8741` n `122` status `ready` deltaP `-2.7639` edge `-0.203` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.8625` n `108` status `ready` deltaP `-15.3935` edge `-0.3742` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-37.4144` n `108` status `ready` deltaP `-26.4468` edge `-1.5331` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
