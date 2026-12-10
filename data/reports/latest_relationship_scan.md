# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T06:37:26.675407+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9354`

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

- `news_risk_high->crypto_major_24h` score `81.2396` n `49` status `ready` deltaP `45.9609` edge `6.5752` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.0149` n `49` status `ready` deltaP `41.6667` edge `5.5568` maxDD `0.0`
- `news_risk_high->unknown_24h` score `55.5191` n `49` status `ready` deltaP `3.2986` edge `4.6046` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.6852` n `31` status `ready` deltaP `51.5244` edge `1.4636` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.3522` n `49` status `ready` deltaP `43.704` edge `1.2552` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.5198` n `49` status `ready` deltaP `31.1162` edge `0.9727` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.0045` n `49` status `ready` deltaP `28.2198` edge `0.7252` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.4372` n `31` status `ready` deltaP `29.2732` edge `0.642` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2702` n `49` status `ready` deltaP `41.3513` edge `0.3791` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.8492` n `49` status `ready` deltaP `49.8228` edge `0.1695` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.5998` n `49` status `ready` deltaP `49.3481` edge `0.1419` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9005` n `31` status `ready` deltaP `16.9113` edge `0.3243` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3006` n `49` status `ready` deltaP `45.4704` edge `0.0742` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.4005` n `49` status `ready` deltaP `30.5314` edge `0.0146` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3494` n `49` status `ready` deltaP `9.5381` edge `0.2606` maxDD `-8.2723`
- `market_context_high->equity_4h` score `1.7201` n `31` status `ready` deltaP `15.8881` edge `0.0898` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7194` n `31` status `ready` deltaP `22.2365` edge `0.0262` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.6279` n `31` status `ready` deltaP `19.876` edge `0.0214` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5393` n `49` status `ready` deltaP `22.4614` edge `0.0135` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3285` n `49` status `ready` deltaP `17.8663` edge `0.0184` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
