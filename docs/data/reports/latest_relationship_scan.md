# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T21:52:55.407421+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12967`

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

- `risk_on_high->unknown_24h` score `417.1318` n `54` status `ready` deltaP `0.8681` edge `34.7552` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `417.1318` n `54` status `ready` deltaP `0.8681` edge `34.7552` maxDD `0.0`
- `news_risk_high->unknown_24h` score `411.2242` n `74` status `ready` deltaP `0.8681` edge `34.2629` maxDD `0.0`
- `market_context_high->unknown_24h` score `294.5002` n `234` status `ready` deltaP `0.8681` edge `24.5359` maxDD `0.0`
- `risk_on_high->unknown_4h` score `100.6534` n `54` status `ready` deltaP `7.3171` edge `8.339` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `100.6534` n `54` status `ready` deltaP `7.3171` edge `8.339` maxDD `0.0`
- `market_context_high->unknown_4h` score `76.0002` n `241` status `ready` deltaP `3.1677` edge `6.3295` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.1672` n `83` status `ready` deltaP `-5.6543` edge `2.9959` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.8363` n `54` status `ready` deltaP `49.3055` edge `0.0876` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.8363` n `54` status `ready` deltaP `49.3055` edge `0.0876` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9058` n `74` status `ready` deltaP `37.317` edge `0.1178` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.857` n `74` status `ready` deltaP `25.0891` edge `0.2991` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.7345` n `74` status `ready` deltaP `13.8373` edge `0.3602` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `1.0146` n `83` status `ready` deltaP `16.3147` edge `0.02` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9977` n `54` status `ready` deltaP `16.4916` edge `0.0093` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9977` n `54` status `ready` deltaP `16.4916` edge `0.0093` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2252` n `83` status `ready` deltaP `8.4229` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.1909` n `83` status `ready` deltaP `3.4756` edge `0.0913` maxDD `-3.8849`
- `news_risk_high->crypto_alt_4h` score `0.1882` n `83` status `ready` deltaP `12.9261` edge `0.1673` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
