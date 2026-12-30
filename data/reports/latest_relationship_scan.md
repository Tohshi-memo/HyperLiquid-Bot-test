# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T20:22:35.412840+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13121`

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

- `risk_on_high->unknown_24h` score `414.4426` n `54` status `ready` deltaP `0.8681` edge `34.5311` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `414.4426` n `54` status `ready` deltaP `0.8681` edge `34.5311` maxDD `0.0`
- `news_risk_high->unknown_24h` score `408.535` n `74` status `ready` deltaP `0.8681` edge `34.0388` maxDD `0.0`
- `market_context_high->unknown_24h` score `276.8302` n `238` status `ready` deltaP `0.8681` edge `23.0634` maxDD `0.0`
- `risk_on_high->unknown_4h` score `96.6852` n `54` status `ready` deltaP `7.4695` edge `8.0073` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.6852` n `54` status `ready` deltaP `7.4695` edge `8.0073` maxDD `0.0`
- `market_context_high->unknown_4h` score `82.8324` n `241` status `ready` deltaP `2.9052` edge `6.9006` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.178` n `83` status `ready` deltaP `-5.6543` edge `2.9968` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.735` n `54` status `ready` deltaP `48.2638` edge `0.0861` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.735` n `54` status `ready` deltaP `48.2638` edge `0.0861` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7481` n `74` status `ready` deltaP `36.2753` edge `0.1116` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8601` n `74` status `ready` deltaP `25.0891` edge `0.2995` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.5556` n `74` status `ready` deltaP `12.7956` edge `0.3442` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `1.0207` n `83` status `ready` deltaP `16.4671` edge `0.0195` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6063` n `83` status `ready` deltaP `12.9644` edge `0.0149` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.2209` n `83` status `ready` deltaP `3.6253` edge `0.0928` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.2131` n `83` status `ready` deltaP `4.9798` edge `0.0796` maxDD `-5.2699`
- `news_risk_high->fx_1h` score `0.2011` n `83` status `ready` deltaP `7.9738` edge `0.0002` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
