# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T17:22:31.598049+00:00`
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

- `risk_on_high->unknown_24h` score `408.2998` n `54` status `ready` deltaP `0.8681` edge `34.0192` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `408.2998` n `54` status `ready` deltaP `0.8681` edge `34.0192` maxDD `0.0`
- `news_risk_high->unknown_24h` score `402.3922` n `74` status `ready` deltaP `0.8681` edge `33.5269` maxDD `0.0`
- `market_context_high->unknown_24h` score `285.5542` n `238` status `ready` deltaP `0.8681` edge `23.7904` maxDD `0.0`
- `risk_on_high->unknown_4h` score `101.502` n `54` status `ready` deltaP `7.4695` edge `8.4087` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `101.502` n `54` status `ready` deltaP `7.4695` edge `8.4087` maxDD `0.0`
- `market_context_high->unknown_4h` score `68.9596` n `252` status `ready` deltaP `3.1044` edge `5.7432` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3064` n `83` status `ready` deltaP `-5.6543` edge `3.0075` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.5323` n `54` status `ready` deltaP `46.1805` edge `0.0831` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.5323` n `54` status `ready` deltaP `46.1805` edge `0.0831` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.405` n `74` status `ready` deltaP `34.192` edge `0.0969` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8133` n `74` status `ready` deltaP `25.0891` edge `0.2935` maxDD `-3.596`
- `news_risk_high->equity_24h` score `0.9816` n `74` status `ready` deltaP `10.7123` edge `0.2845` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9575` n `54` status `ready` deltaP `16.0343` edge `0.009` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9575` n `54` status `ready` deltaP `16.0343` edge `0.009` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7856` n `83` status `ready` deltaP `14.6378` edge `0.0121` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5612` n `83` status `ready` deltaP `12.2159` edge `0.0141` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1777` n `83` status `ready` deltaP `7.5247` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.0211` n `83` status `ready` deltaP `10.2556` edge `-0.0027` maxDD `-0.7036`
- `news_risk_high->crypto_alt_1h` score `-0.0045` n `83` status `ready` deltaP `2.4277` edge `0.082` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
