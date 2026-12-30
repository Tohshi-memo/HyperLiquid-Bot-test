# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T18:37:32.908124+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `411.0478` n `54` status `ready` deltaP `0.8681` edge `34.2482` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `411.0478` n `54` status `ready` deltaP `0.8681` edge `34.2482` maxDD `0.0`
- `news_risk_high->unknown_24h` score `405.1402` n `74` status `ready` deltaP `0.8681` edge `33.7559` maxDD `0.0`
- `market_context_high->unknown_24h` score `281.6494` n `238` status `ready` deltaP `0.8681` edge `23.465` maxDD `0.0`
- `risk_on_high->unknown_4h` score `99.0336` n `54` status `ready` deltaP `7.4695` edge `8.203` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `99.0336` n `54` status `ready` deltaP `7.4695` edge `8.203` maxDD `0.0`
- `market_context_high->unknown_4h` score `75.1745` n `247` status `ready` deltaP `3.0161` edge `6.2617` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3616` n `83` status `ready` deltaP `-5.6543` edge `3.0121` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.615` n `54` status `ready` deltaP `47.0486` edge `0.0842` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.615` n `54` status `ready` deltaP `47.0486` edge `0.0842` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.5656` n `74` status `ready` deltaP `35.06` edge `0.1045` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.832` n `74` status `ready` deltaP `25.0891` edge `0.2959` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.2646` n `74` status `ready` deltaP `11.5803` edge `0.315` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9575` n `54` status `ready` deltaP `16.0343` edge `0.009` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9575` n `54` status `ready` deltaP `16.0343` edge `0.009` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.891` n `83` status `ready` deltaP `15.4` edge `0.0158` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5837` n `83` status `ready` deltaP `12.5153` edge `0.015` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1614` n `83` status `ready` deltaP `7.2253` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.1178` n `83` status `ready` deltaP `3.1762` edge `0.0872` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.1172` n `83` status `ready` deltaP `4.381` edge `0.0756` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
