# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T23:07:27.231931+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6078`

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

- `market_context_high->unknown_4h` score `293.9295` n `116` status `ready` deltaP `1.9344` edge `24.4879` maxDD `-0.2004`
- `market_context_high->equity_24h` score `6.1897` n `116` status `ready` deltaP `13.6135` edge `0.4447` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `5.9806` n `116` status `ready` deltaP `15.7747` edge `1.6789` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `5.321` n `116` status `ready` deltaP `39.6552` edge `0.2714` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.6212` n `116` status `ready` deltaP `18.1297` edge `0.6923` maxDD `-24.836`
- `market_context_high->index_24h` score `1.3228` n `116` status `ready` deltaP `14.1344` edge `0.0687` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4207` n `116` status `ready` deltaP `12.0277` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.18` n `116` status `ready` deltaP `7.0069` edge `0.0012` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.187` n `116` status `ready` deltaP `16.4452` edge `0.0461` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.2682` n `116` status `ready` deltaP `3.1437` edge `0.0008` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.3042` n `116` status `ready` deltaP `2.9888` edge `0.1399` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.5815` n `116` status `ready` deltaP `-3.4431` edge `-0.0004` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8089` n `116` status `ready` deltaP `-1.3983` edge `0.0402` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-0.9031` n `116` status `ready` deltaP `-0.0631` edge `0.0878` maxDD `-6.9193`
- `market_context_high->equity_1h` score `-0.905` n `116` status `ready` deltaP `-2.2403` edge `-0.0083` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.9429` n `116` status `ready` deltaP `-6.6694` edge `-0.0137` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.6497` n `116` status `ready` deltaP `-2.5966` edge `0.0613` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.7762` n `116` status `ready` deltaP `-9.9033` edge `0.0131` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.8078` n `116` status `ready` deltaP `-15.328` edge `-0.0386` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6348` n `116` status `ready` deltaP `3.0472` edge `-0.14` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
