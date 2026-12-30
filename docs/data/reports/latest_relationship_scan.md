# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T13:22:33.180793+00:00`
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

- `risk_on_high->unknown_24h` score `400.1086` n `54` status `ready` deltaP `0.8681` edge `33.3366` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `400.1086` n `54` status `ready` deltaP `0.8681` edge `33.3366` maxDD `0.0`
- `news_risk_high->unknown_24h` score `394.201` n `74` status `ready` deltaP `0.8681` edge `32.8443` maxDD `0.0`
- `market_context_high->unknown_24h` score `359.6434` n `224` status `ready` deltaP `0.8681` edge `29.9645` maxDD `0.0`
- `risk_on_high->unknown_4h` score `98.16` n `54` status `ready` deltaP `7.4695` edge `8.1302` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.16` n `54` status `ready` deltaP `7.4695` edge `8.1302` maxDD `0.0`
- `market_context_high->unknown_4h` score `61.7947` n `254` status `ready` deltaP `3.1388` edge `5.1459` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.4292` n `83` status `ready` deltaP `-5.3549` edge `2.9324` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.2429` n `54` status `ready` deltaP `43.4027` edge `0.0775` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.2429` n `54` status `ready` deltaP `43.4027` edge `0.0775` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.8276` n `74` status `ready` deltaP `31.4142` edge `0.0673` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7182` n `74` status `ready` deltaP `25.0891` edge `0.2813` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.139` n `54` status `ready` deltaP `18.1685` edge `0.0099` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.139` n `54` status `ready` deltaP `18.1685` edge `0.0099` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7144` n `83` status `ready` deltaP `14.3329` edge `0.0082` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5759` n `83` status `ready` deltaP `12.5153` edge `0.014` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.226` n `83` status `ready` deltaP `8.4229` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1391` n `83` status `ready` deltaP `12.3898` edge `-0.0018` maxDD `-0.7036`
- `news_risk_high->equity_24h` score `0.0829` n `74` status `ready` deltaP `7.9345` edge `0.1878` maxDD `-8.4057`
- `news_risk_high->crypto_major_1h` score `-0.0099` n `83` status `ready` deltaP `3.6325` edge `0.07` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
