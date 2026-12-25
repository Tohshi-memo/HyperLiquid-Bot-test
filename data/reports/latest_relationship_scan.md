# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T09:37:35.117639+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `news_risk_high->unknown_1h` score `52.9035` n `33` status `ready` deltaP `0.9799` edge `4.4297` maxDD `-1.2083`
- `news_risk_high->metal_1h` score `0.8376` n `33` status `ready` deltaP `13.6727` edge `0.0` maxDD `-0.0414`
- `news_risk_high->fx_1h` score `0.765` n `33` status `ready` deltaP `16.2176` edge `0.0027` maxDD `-0.0197`
- `market_context_high->metal_24h` score `0.1217` n `140` status `ready` deltaP `10.4754` edge `0.0481` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `0.1108` n `33` status `ready` deltaP `6.3782` edge `0.0221` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `-0.1542` n `33` status `ready` deltaP `6.7139` edge `-0.0017` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.363` n `140` status `ready` deltaP `4.1489` edge `0.0045` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4359` n `140` status `ready` deltaP `2.5449` edge `-0.0005` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6467` n `140` status `ready` deltaP `7.7265` edge `-0.0035` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6736` n `140` status `ready` deltaP `-0.4491` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0103` n `140` status `ready` deltaP `-1.9034` edge `-0.0103` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0497` n `140` status `ready` deltaP `-0.6969` edge `0.0034` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.0583` n `33` status `ready` deltaP `-11.4272` edge `-0.0057` maxDD `-0.3036`
- `market_context_high->index_4h` score `-1.0708` n `140` status `ready` deltaP `-4.8868` edge `0.003` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.1129` n `140` status `ready` deltaP `-0.1758` edge `0.0106` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6463` n `140` status `ready` deltaP `-0.1045` edge `-0.0022` maxDD `-1.0771`
- `news_risk_high->index_1h` score `-2.5121` n `33` status `ready` deltaP `-26.243` edge `-0.0069` maxDD `-0.1993`
- `market_context_high->equity_4h` score `-2.5353` n `140` status `ready` deltaP `-8.3058` edge `-0.0124` maxDD `-12.5811`
- `news_risk_high->equity_1h` score `-2.7754` n `33` status `ready` deltaP `-18.7625` edge `-0.0492` maxDD `-1.2266`
- `market_context_high->equity_1h` score `-2.8227` n `140` status `ready` deltaP `-4.2387` edge `-0.0256` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
