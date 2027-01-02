# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T00:52:41.419858+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11093`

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

- `news_risk_high->unknown_24h` score `746.8573` n `43` status `ready` deltaP `3.6458` edge `62.2138` maxDD `0.0`
- `risk_on_high->unknown_24h` score `662.3221` n `54` status `ready` deltaP `3.6458` edge `55.1692` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `662.3221` n `54` status `ready` deltaP `3.6458` edge `55.1692` maxDD `0.0`
- `market_context_high->unknown_24h` score `529.6729` n `235` status `ready` deltaP `3.6458` edge `44.1151` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.7` n `54` status `ready` deltaP `5.6402` edge `19.1874` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.7` n `54` status `ready` deltaP `5.6402` edge `19.1874` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.8791` n `245` status `ready` deltaP `1.5586` edge `11.9968` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `81.1404` n `50` status `ready` deltaP `5.6402` edge `6.7241` maxDD `0.0`
- `news_risk_high->unknown_1h` score `53.9526` n `50` status `ready` deltaP `-5.2216` edge `4.5524` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.7` n `54` status `ready` deltaP `-7.7401` edge `4.0536` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7` n `54` status `ready` deltaP `-7.7401` edge `4.0536` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5753` n `245` status `ready` deltaP `0.1662` edge `2.9905` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `9.3002` n `43` status `ready` deltaP `48.3002` edge `0.4629` maxDD `-0.1239`
- `news_risk_high->crypto_major_24h` score `7.9602` n `43` status `ready` deltaP `28.4117` edge `1.0558` maxDD `-14.3074`
- `risk_on_high->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `6.2342` n `43` status `ready` deltaP `49.7577` edge `0.1921` maxDD `-0.0105`
- `news_risk_high->crypto_alt_24h` score `1.7356` n `43` status `ready` deltaP `2.5154` edge `0.5215` maxDD `-18.927`
- `news_risk_high->index_24h` score `1.6193` n `43` status `ready` deltaP `25.0162` edge `0.0296` maxDD `-1.2479`
- `risk_on_high->fx_4h` score `1.4431` n `54` status `ready` deltaP `21.3697` edge `0.0139` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
