# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T18:52:30.862321+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3919`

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

- `market_context_high->unknown_4h` score `958.3898` n `52` status `ready` deltaP `1.8879` edge `79.8599` maxDD `-0.2004`
- `market_context_high->unknown_1h` score `228.5991` n `52` status `ready` deltaP `3.4891` edge `19.0353` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.3108` n `52` status `ready` deltaP `66.3194` edge `4.9171` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.2678` n `52` status `ready` deltaP `64.0625` edge `4.2619` maxDD `0.0`
- `market_context_high->equity_24h` score `26.6924` n `52` status `ready` deltaP `35.5903` edge `1.9871` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.8005` n `52` status `ready` deltaP `51.97` edge `1.7789` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.8243` n `52` status `ready` deltaP `47.6431` edge `1.3922` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7254` n `52` status `ready` deltaP `33.9822` edge `0.4451` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.0534` n `52` status `ready` deltaP `40.6384` edge `0.5975` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.6765` n `52` status `ready` deltaP `36.1111` edge `0.2323` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.8693` n `52` status `ready` deltaP `9.9839` edge `0.2945` maxDD `-7.0456`
- `market_context_high->index_4h` score `1.8508` n `52` status `ready` deltaP `18.6914` edge `0.0573` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5629` n `52` status `ready` deltaP `8.6366` edge `0.2393` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.6539` n `52` status `ready` deltaP `7.9854` edge `0.0775` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.2533` n `52` status `ready` deltaP `7.3123` edge `0.0007` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.4027` n `52` status `ready` deltaP `7.106` edge `-0.0105` maxDD `-1.3012`
- `market_context_high->commodity_1h` score `-0.4578` n `52` status `ready` deltaP `0.4721` edge `-0.0057` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.4844` n `52` status `ready` deltaP `0.1037` edge `0.004` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.5835` n `52` status `ready` deltaP `-1.3933` edge `0.0184` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.8601` n `52` status `ready` deltaP `8.4802` edge `0.0129` maxDD `-5.0429`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
