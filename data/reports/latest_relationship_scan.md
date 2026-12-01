# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T12:52:28.865624+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8064`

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

- `market_context_high->unknown_4h` score `44.9304` n `116` status `ready` deltaP `0.7149` edge `3.7461` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.7611` n `92` status `ready` deltaP `27.0607` edge `0.0587` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3834` n `116` status `ready` deltaP `11.4289` edge `0.0013` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2177` n `116` status `ready` deltaP `6.7021` edge `-0.0016` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5664` n `116` status `ready` deltaP `-1.7964` edge `-0.0045` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6314` n `116` status `ready` deltaP `-3.8922` edge `-0.0038` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.6348` n `92` status `ready` deltaP `2.2343` edge `-0.0151` maxDD `-0.2158`
- `market_context_high->fx_24h` score `-0.8069` n `92` status `ready` deltaP `10.5828` edge `0.0057` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9016` n `116` status `ready` deltaP `-6.2203` edge `-0.0114` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.0127` n `116` status `ready` deltaP `8.9834` edge `0.2874` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1461` n `116` status `ready` deltaP `-2.7256` edge `-0.0357` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4082` n `116` status `ready` deltaP `-11.1544` edge `0.0284` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6667` n `116` status `ready` deltaP `-5.6938` edge `0.0231` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-1.7575` n `116` status `ready` deltaP `-1.2826` edge `-0.0131` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.8206` n `116` status `ready` deltaP `-8.8362` edge `0.0003` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3796` n `116` status `ready` deltaP `-10.7548` edge `-0.0334` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8181` n `116` status `ready` deltaP `-8.884` edge `-0.0457` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.8197` n `92` status `ready` deltaP `-9.2316` edge `-0.2467` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-4.7893` n `92` status `ready` deltaP `4.8384` edge `-0.4117` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8524` n `116` status `ready` deltaP `-3.853` edge `-0.0535` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
