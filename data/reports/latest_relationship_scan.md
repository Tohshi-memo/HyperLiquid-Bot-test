# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T01:37:36.897525+00:00`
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

- `market_context_high->metal_24h` score `-0.4857` n `109` status `ready` deltaP `5.4441` edge `0.0227` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4919` n `118` status `ready` deltaP `0.9489` edge `-0.0028` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.6479` n `118` status `ready` deltaP `-3.4406` edge `-0.0075` maxDD `-0.8764`
- `market_context_high->commodity_4h` score `-0.9103` n `115` status `ready` deltaP `5.5342` edge `-0.0118` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9259` n `115` status `ready` deltaP `6.979` edge `0.0036` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.4192` n `118` status `ready` deltaP `-4.1891` edge `-0.0091` maxDD `-1.1656`
- `market_context_high->index_1h` score `-1.6238` n `118` status `ready` deltaP `-10.6693` edge `-0.0105` maxDD `-0.6287`
- `market_context_high->metal_4h` score `-1.7625` n `115` status `ready` deltaP `-1.6092` edge `-0.0104` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2023` n `115` status `ready` deltaP `-10.513` edge `-0.0097` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.7942` n `118` status `ready` deltaP `-7.9265` edge `-0.1152` maxDD `-10.8814`
- `market_context_high->commodity_24h` score `-3.0573` n `109` status `ready` deltaP `-4.1571` edge `-0.1272` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.3863` n `115` status `ready` deltaP `-14.9682` edge `-0.1375` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.7903` n `109` status `ready` deltaP `-0.6785` edge `-0.0088` maxDD `-5.5361`
- `market_context_high->index_24h` score `-4.0224` n `109` status `ready` deltaP `-17.8931` edge `-0.0638` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.541` n `115` status `ready` deltaP `0.9716` edge `-0.2468` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-4.5604` n `118` status `ready` deltaP `-17.7027` edge `-0.1033` maxDD `-7.3639`
- `market_context_high->crypto_major_1h` score `-5.4685` n `118` status `ready` deltaP `-11.1184` edge `-0.1393` maxDD `-12.0497`
- `market_context_high->crypto_alt_4h` score `-6.5731` n `115` status `ready` deltaP `-2.0215` edge `-0.2256` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.1856` n `109` status `ready` deltaP `-21.91` edge `-0.7513` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.3233` n `109` status `ready` deltaP `-26.072` edge `-1.5361` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
