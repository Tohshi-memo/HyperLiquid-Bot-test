# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T19:22:48.814275+00:00`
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

- `risk_on_high->unknown_24h` score `412.5994` n `54` status `ready` deltaP `0.8681` edge `34.3775` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `412.5994` n `54` status `ready` deltaP `0.8681` edge `34.3775` maxDD `0.0`
- `news_risk_high->unknown_24h` score `406.6918` n `74` status `ready` deltaP `0.8681` edge `33.8852` maxDD `0.0`
- `market_context_high->unknown_24h` score `279.4474` n `238` status `ready` deltaP `0.8681` edge `23.2815` maxDD `0.0`
- `risk_on_high->unknown_4h` score `98.64` n `54` status `ready` deltaP `7.4695` edge `8.1702` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.64` n `54` status `ready` deltaP `7.4695` edge `8.1702` maxDD `0.0`
- `market_context_high->unknown_4h` score `80.7261` n `244` status `ready` deltaP `2.9613` edge `6.7247` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3604` n `83` status `ready` deltaP `-5.6543` edge `3.012` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.6674` n `54` status `ready` deltaP `47.5694` edge `0.0851` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.6674` n `54` status `ready` deltaP `47.5694` edge `0.0851` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.6421` n `74` status `ready` deltaP `35.5809` edge `0.1074` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8437` n `74` status `ready` deltaP `25.0891` edge `0.2974` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.404` n `74` status `ready` deltaP `12.1012` edge `0.3294` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9831` n `54` status `ready` deltaP `16.3392` edge `0.0091` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9831` n `54` status `ready` deltaP `16.3392` edge `0.0091` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9504` n `83` status `ready` deltaP `15.8573` edge `0.0177` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5728` n `83` status `ready` deltaP `12.3656` edge `0.0146` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.2089` n `83` status `ready` deltaP `3.6253` edge `0.0918` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.1951` n `83` status `ready` deltaP `4.8301` edge `0.0791` maxDD `-5.2699`
- `news_risk_high->fx_1h` score `0.1769` n `83` status `ready` deltaP `7.5247` edge `0.0001` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
