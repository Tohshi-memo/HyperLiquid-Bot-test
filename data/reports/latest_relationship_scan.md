# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T23:31:29.169653+00:00`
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

- `risk_on_high->unknown_24h` score `420.295` n `54` status `ready` deltaP `0.8681` edge `35.0188` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.295` n `54` status `ready` deltaP `0.8681` edge `35.0188` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.3874` n `74` status `ready` deltaP `0.8681` edge `34.5265` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.7446` n `229` status `ready` deltaP `0.8681` edge `26.6396` maxDD `0.0`
- `risk_on_high->unknown_4h` score `124.915` n `54` status `ready` deltaP `7.3171` edge `10.3608` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `124.915` n `54` status `ready` deltaP `7.3171` edge `10.3608` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.1507` n `239` status `ready` deltaP `3.133` edge `4.6756` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.5168` n `83` status `ready` deltaP `-5.5046` edge `2.9407` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.9515` n `54` status `ready` deltaP `50.5208` edge `0.0891` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.9515` n `54` status `ready` deltaP `50.5208` edge `0.0891` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.0726` n `74` status `ready` deltaP `38.5322` edge `0.1236` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `1.8843` n `74` status `ready` deltaP `15.0525` edge `0.3713` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8515` n `74` status `ready` deltaP `25.0891` edge `0.2984` maxDD `-3.596`
- `risk_on_high->fx_4h` score `0.9977` n `54` status `ready` deltaP `16.4916` edge `0.0093` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9977` n `54` status `ready` deltaP `16.4916` edge `0.0093` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9586` n `83` status `ready` deltaP `15.7049` edge `0.0194` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6367` n `83` status `ready` deltaP `13.4135` edge `0.0158` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2011` n `83` status `ready` deltaP `7.9738` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.1141` n `83` status `ready` deltaP `3.3259` edge `0.0859` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.0536` n `83` status `ready` deltaP `4.5307` edge `0.0693` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
