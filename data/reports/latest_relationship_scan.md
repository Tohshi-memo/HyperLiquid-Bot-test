# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T01:07:29.337171+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8688`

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

- `market_context_high->fx_1h` score `-0.4252` n `116` status `ready` deltaP `1.6467` edge `-0.0025` maxDD `-0.5128`
- `market_context_high->metal_24h` score `-0.4881` n `109` status `ready` deltaP `5.4441` edge `0.0225` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6058` n `116` status `ready` deltaP `-2.9217` edge `-0.0071` maxDD `-0.7536`
- `market_context_high->fx_4h` score `-0.9247` n `115` status `ready` deltaP `6.979` edge `0.0037` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-0.9479` n `115` status `ready` deltaP `5.2294` edge `-0.0129` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.3284` n `116` status `ready` deltaP `-3.3708` edge `-0.0083` maxDD `-1.0611`
- `market_context_high->index_1h` score `-1.5464` n `116` status `ready` deltaP `-10.1177` edge `-0.0096` maxDD `-0.4783`
- `market_context_high->metal_4h` score `-1.7771` n `115` status `ready` deltaP `-1.7616` edge `-0.0106` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2229` n `115` status `ready` deltaP `-10.6655` edge `-0.0104` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.6416` n `116` status `ready` deltaP `-7.3457` edge `-0.1124` maxDD `-10.1833`
- `market_context_high->commodity_24h` score `-3.0681` n `109` status `ready` deltaP `-4.1571` edge `-0.1281` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4418` n `115` status `ready` deltaP `-15.1207` edge `-0.1436` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.7529` n `109` status `ready` deltaP `-0.3313` edge `-0.008` maxDD `-5.5361`
- `market_context_high->index_24h` score `-4.0742` n `109` status `ready` deltaP `-18.2403` edge `-0.0658` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-4.3209` n `116` status `ready` deltaP `-17.0452` edge `-0.098` maxDD `-6.5421`
- `market_context_high->crypto_major_4h` score `-4.6122` n `115` status `ready` deltaP `0.6667` edge `-0.2539` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-5.135` n `116` status `ready` deltaP `-10.5668` edge `-0.1348` maxDD `-11.1469`
- `market_context_high->crypto_alt_4h` score `-6.6695` n `115` status `ready` deltaP `-2.3263` edge `-0.2316` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.469` n `109` status `ready` deltaP `-22.2573` edge `-0.7726` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.203` n `109` status `ready` deltaP `-25.7248` edge `-1.523` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
