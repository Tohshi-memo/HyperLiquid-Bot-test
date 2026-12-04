# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T09:37:32.074594+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6813`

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

- `market_context_high->unknown_4h` score `254.1107` n `116` status `ready` deltaP `0.7149` edge `21.1778` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1598` n `116` status `ready` deltaP `17.5108` edge `1.5621` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5323` n `116` status `ready` deltaP `37.7455` edge `0.2184` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2255` n `116` status `ready` deltaP `10.8358` edge `0.2162` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `2.0184` n `116` status `ready` deltaP `17.3675` edge `0.6201` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4869` n `116` status `ready` deltaP `13.2253` edge `0.0026` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.4678` n `116` status `ready` deltaP `8.2316` edge `0.0368` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1218` n `116` status `ready` deltaP `21.8272` edge `0.0498` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0527` n `116` status `ready` deltaP `11.1228` edge `0.0036` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2869` n `116` status `ready` deltaP `2.6946` edge `0.0014` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5826` n `116` status `ready` deltaP `2.39` edge `0.1082` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.5948` n `116` status `ready` deltaP `-3.5928` edge `-0.0011` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7614` n `116` status `ready` deltaP `-4.4239` edge `-0.0054` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8745` n `116` status `ready` deltaP `-2.4653` edge `0.0389` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.958` n `116` status `ready` deltaP `-2.5397` edge `-0.0131` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0037` n `116` status `ready` deltaP `-0.9777` edge `0.081` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8616` n `116` status `ready` deltaP `-11.2752` edge `0.0113` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0901` n `116` status `ready` deltaP `-4.6924` edge `0.0188` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.1741` n `116` status `ready` deltaP `-12.4317` edge `-0.0051` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1185` n `116` status `ready` deltaP `0.6166` edge `-0.1641` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
