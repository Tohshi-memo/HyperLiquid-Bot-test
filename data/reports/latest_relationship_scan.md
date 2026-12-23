# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T02:37:34.214021+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->fx_1h` score `-0.4013` n `122` status `ready` deltaP `1.9461` edge `-0.0019` maxDD `-0.5612`
- `market_context_high->metal_24h` score `-0.4471` n `109` status `ready` deltaP `5.7913` edge `0.0236` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.7357` n `122` status `ready` deltaP `-4.5475` edge `-0.0086` maxDD `-1.0987`
- `market_context_high->commodity_4h` score `-0.8557` n `115` status `ready` deltaP `5.9916` edge `-0.0103` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9563` n `115` status `ready` deltaP `6.6741` edge `0.0031` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.3647` n `122` status `ready` deltaP `-3.5854` edge `-0.0082` maxDD `-1.1966`
- `market_context_high->metal_4h` score `-1.7711` n `115` status `ready` deltaP `-1.7616` edge `-0.0101` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.8531` n `122` status `ready` deltaP `-11.4042` edge `-0.0122` maxDD `-0.9622`
- `market_context_high->index_4h` score `-2.1296` n `115` status `ready` deltaP `-9.9033` edge `-0.0077` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-3.0381` n `109` status `ready` deltaP `-4.1571` edge `-0.1256` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.2056` n `115` status `ready` deltaP `-14.3585` edge `-0.1184` maxDD `-7.748`
- `market_context_high->crypto_alt_1h` score `-3.3135` n `122` status `ready` deltaP `-8.717` edge `-0.1266` maxDD `-13.5412`
- `market_context_high->fx_24h` score `-3.8639` n `109` status `ready` deltaP `-1.373` edge `-0.0103` maxDD `-5.5361`
- `market_context_high->index_24h` score `-3.914` n `109` status `ready` deltaP `-17.1987` edge `-0.0594` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.301` n `115` status `ready` deltaP `1.5814` edge `-0.2201` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.2186` n `122` status `ready` deltaP `-18.504` edge `-0.1183` maxDD `-10.1245`
- `market_context_high->crypto_alt_4h` score `-6.2688` n `115` status `ready` deltaP `-1.4117` edge `-0.2043` maxDD `-18.6948`
- `market_context_high->crypto_major_1h` score `-6.4839` n `122` status `ready` deltaP `-12.003` edge `-0.1577` maxDD `-15.542`
- `market_context_high->equity_24h` score `-16.5517` n `109` status `ready` deltaP `-21.2156` edge `-0.7031` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4028` n `109` status `ready` deltaP `-26.072` edge `-1.5463` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
