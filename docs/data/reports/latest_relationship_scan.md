# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T23:52:57.559572+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12807`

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

- `risk_on_high->unknown_24h` score `420.7042` n `54` status `ready` deltaP `0.8681` edge `35.0529` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.7042` n `54` status `ready` deltaP `0.8681` edge `35.0529` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.7966` n `74` status `ready` deltaP `0.8681` edge `34.5606` maxDD `0.0`
- `market_context_high->unknown_24h` score `320.1538` n `229` status `ready` deltaP `0.8681` edge `26.6737` maxDD `0.0`
- `risk_on_high->unknown_4h` score `124.8068` n `54` status `ready` deltaP `7.1646` edge `10.3528` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `124.8068` n `54` status `ready` deltaP `7.1646` edge `10.3528` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.0425` n `239` status `ready` deltaP `2.9805` edge `4.6676` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.1396` n `83` status `ready` deltaP `-5.5046` edge `2.9926` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.969` n `54` status `ready` deltaP `50.6944` edge `0.0894` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.969` n `54` status `ready` deltaP `50.6944` edge `0.0894` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.0973` n `74` status `ready` deltaP `38.7059` edge `0.1245` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `1.9043` n `74` status `ready` deltaP `15.2262` edge `0.3727` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8492` n `74` status `ready` deltaP `25.0891` edge `0.2981` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0099` n `54` status `ready` deltaP `16.6441` edge `0.0093` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0099` n `54` status `ready` deltaP `16.6441` edge `0.0093` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.972` n `83` status `ready` deltaP `15.8573` edge `0.0195` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6367` n `83` status `ready` deltaP `13.4135` edge `0.0158` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2011` n `83` status `ready` deltaP `7.9738` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.0746` n `83` status `ready` deltaP `3.0265` edge `0.0846` maxDD `-3.8849`
- `news_risk_high->fx_4h` score `0.0552` n `83` status `ready` deltaP `10.8654` edge `-0.0024` maxDD `-0.7036`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
