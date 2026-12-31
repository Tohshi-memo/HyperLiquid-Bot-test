# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T10:52:33.055540+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12525`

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

- `news_risk_high->unknown_24h` score `414.9357` n `83` status `ready` deltaP `0.5208` edge `34.5745` maxDD `0.0`
- `risk_on_high->unknown_24h` score `414.2121` n `54` status `ready` deltaP `0.5208` edge `34.5142` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `414.2121` n `54` status `ready` deltaP `0.5208` edge `34.5142` maxDD `0.0`
- `market_context_high->unknown_24h` score `337.1805` n `225` status `ready` deltaP `0.5208` edge `28.0949` maxDD `0.0`
- `risk_on_high->unknown_4h` score `163.0354` n `54` status `ready` deltaP `6.4024` edge `13.5436` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `163.0354` n `54` status `ready` deltaP `6.4024` edge `13.5436` maxDD `0.0`
- `market_context_high->unknown_4h` score `93.1854` n `235` status `ready` deltaP `2.1471` edge `7.7684` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.9437` n `83` status `ready` deltaP `-6.4028` edge `4.5656` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.2828` n `54` status `ready` deltaP `-5.6442` edge `1.5882` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.2828` n `54` status `ready` deltaP `-5.6442` edge `1.5882` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.3557` n `235` status `ready` deltaP `2.236` edge `0.9584` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.7505` n `54` status `ready` deltaP `58.3333` edge `0.1036` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.7505` n `54` status `ready` deltaP `58.3333` edge `0.1036` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.0437` n `83` status `ready` deltaP `39.3302` edge `0.1992` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6386` n `83` status `ready` deltaP `26.1547` edge `0.264` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2862` n `54` status `ready` deltaP `19.6928` edge `0.012` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2862` n `54` status `ready` deltaP `19.6928` edge `0.012` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.1686` n `83` status `ready` deltaP `16.1542` edge `0.2722` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7615` n `83` status `ready` deltaP `16.4671` edge `-0.0021` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6382` n `83` status `ready` deltaP `14.162` edge `0.011` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
