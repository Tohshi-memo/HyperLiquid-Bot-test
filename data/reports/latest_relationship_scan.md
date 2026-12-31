# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T09:52:37.048190+00:00`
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

- `news_risk_high->unknown_24h` score `416.311` n `83` status `ready` deltaP `0.8681` edge `34.6868` maxDD `0.0`
- `risk_on_high->unknown_24h` score `415.5874` n `54` status `ready` deltaP `0.8681` edge `34.6265` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `415.5874` n `54` status `ready` deltaP `0.8681` edge `34.6265` maxDD `0.0`
- `market_context_high->unknown_24h` score `338.5558` n `225` status `ready` deltaP `0.8681` edge `28.2072` maxDD `0.0`
- `risk_on_high->unknown_4h` score `163.0978` n `54` status `ready` deltaP `6.4024` edge `13.5488` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `163.0978` n `54` status `ready` deltaP `6.4024` edge `13.5488` maxDD `0.0`
- `market_context_high->unknown_4h` score `93.2478` n `235` status `ready` deltaP `2.1471` edge `7.7736` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `51.4357` n `83` status `ready` deltaP `-6.1034` edge `4.3546` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `15.7748` n `54` status `ready` deltaP `-5.3448` edge `1.3772` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `15.7748` n `54` status `ready` deltaP `-5.3448` edge `1.3772` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `8.8476` n `235` status `ready` deltaP `2.5354` edge `0.7474` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.6866` n `54` status `ready` deltaP `57.6388` edge `0.1029` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.6866` n `54` status `ready` deltaP `57.6388` edge `0.1029` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.182` n `83` status `ready` deltaP `40.0247` edge `0.2061` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7379` n `83` status `ready` deltaP `26.8491` edge `0.2721` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.291` n `54` status `ready` deltaP `19.6928` edge `0.0124` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.291` n `54` status `ready` deltaP `19.6928` edge `0.0124` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.067` n `83` status `ready` deltaP `15.4597` edge `0.2638` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7579` n `83` status `ready` deltaP `16.4671` edge `-0.0024` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6343` n `83` status `ready` deltaP `14.162` edge `0.0105` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
