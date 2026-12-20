# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T12:22:26.816376+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8472`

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

- `market_context_high->commodity_1h` score `-0.2163` n `100` status `ready` deltaP `1.6527` edge `0.0072` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.3192` n `94` status `ready` deltaP `6.5289` edge `0.0165` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5926` n `100` status `ready` deltaP `-0.4491` edge `-0.0037` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8674` n `94` status `ready` deltaP `2.8769` edge `-0.0031` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9445` n `100` status `ready` deltaP `0.0` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3492` n `100` status `ready` deltaP `-2.0` edge `-0.0573` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3496` n `94` status `ready` deltaP `-9.8858` edge `-0.0047` maxDD `-0.5272`
- `market_context_high->index_1h` score `-1.6053` n `100` status `ready` deltaP `-11.497` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.2495` n `94` status `ready` deltaP `-8.0566` edge `-0.008` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5476` n `100` status `ready` deltaP `-2.7485` edge `-0.0634` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2585` n `100` status `ready` deltaP `-14.5928` edge `-0.0657` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3161` n `94` status `ready` deltaP `-17.031` edge `-0.1137` maxDD `-7.8321`
- `market_context_high->crypto_alt_4h` score `-4.0401` n `94` status `ready` deltaP `-5.6273` edge `-0.2051` maxDD `-16.028`
- `market_context_high->crypto_major_4h` score `-6.829` n `94` status `ready` deltaP `-1.985` edge `-0.214` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1522` n `100` status `ready` deltaP `4.8563` edge `-4.6155` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-160.3563` n `94` status `ready` deltaP `-13.6222` edge `-13.198` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `249.81` n `27` status `thin_sample` deltaP `10.8853` edge `23.0652` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `77.1078` n `14` status `thin_sample` deltaP `-1.5873` edge `13.7894` maxDD `-0.4319`
- `market_context_high->equity_24h` score `9.1058` n `14` status `thin_sample` deltaP `27.2321` edge `1.4553` maxDD `-0.5321`
- `market_context_high->crypto_alt_24h` score `6.4186` n `14` status `thin_sample` deltaP `28.249` edge `0.9777` maxDD `-1.2544`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
