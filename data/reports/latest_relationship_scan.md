# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T21:52:25.754320+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6114`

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

- `market_context_high->unknown_4h` score `293.4251` n `116` status `ready` deltaP `1.6296` edge `24.4479` maxDD `-0.2004`
- `market_context_high->equity_24h` score `5.6067` n `116` status `ready` deltaP `12.7455` edge `0.4019` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `5.2872` n `116` status `ready` deltaP `15.7747` edge `1.59` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `5.1484` n `116` status `ready` deltaP `38.7871` edge `0.2628` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.2391` n `116` status `ready` deltaP `17.3675` edge `0.6484` maxDD `-24.836`
- `market_context_high->index_24h` score `1.2235` n `116` status `ready` deltaP `13.6135` edge `0.0639` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4441` n `116` status `ready` deltaP `12.4768` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1591` n `116` status `ready` deltaP `16.966` edge `0.0462` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1634` n `116` status `ready` deltaP `7.3118` edge `0.0013` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2861` n `116` status `ready` deltaP `2.8443` edge `0.0005` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5584` n `116` status `ready` deltaP `2.2403` edge `0.1123` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.6002` n `116` status `ready` deltaP `-3.7425` edge `-0.0008` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8128` n `116` status `ready` deltaP `-1.3983` edge `0.0397` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9444` n `116` status `ready` deltaP `-6.6694` edge `-0.0139` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.9689` n `116` status `ready` deltaP `-2.6894` edge `-0.0135` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0355` n `116` status `ready` deltaP `-0.8253` edge `0.0759` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8221` n `116` status `ready` deltaP `-10.6655` edge `0.0123` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-1.9351` n `116` status `ready` deltaP `-3.3451` edge `0.0297` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8298` n `116` status `ready` deltaP `-15.6329` edge `-0.0384` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6132` n `116` status `ready` deltaP `3.0472` edge `-0.1382` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
