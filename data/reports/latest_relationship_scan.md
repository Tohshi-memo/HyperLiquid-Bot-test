# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T21:22:30.594001+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12825`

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

- `news_risk_high->unknown_24h` score `849.4504` n `74` status `ready` deltaP `3.125` edge `70.7667` maxDD `0.0`
- `market_context_high->unknown_4h` score `147.6771` n `154` status `ready` deltaP `5.5887` edge `12.2781` maxDD `-0.3812`
- `market_context_high->unknown_24h` score `21.4418` n `74` status `ready` deltaP `-0.9291` edge `1.808` maxDD `-0.5323`
- `market_context_high->equity_24h` score `6.4768` n `74` status `ready` deltaP `33.4224` edge `0.5587` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `4.5444` n `74` status `ready` deltaP `19.8715` edge `0.4843` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `3.7164` n `74` status `ready` deltaP `16.3992` edge `0.3599` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0719` n `74` status `ready` deltaP `37.9505` edge `0.0435` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.5795` n `74` status `ready` deltaP `18.0227` edge `0.1055` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.1377` n `154` status `ready` deltaP `13.8462` edge `0.1108` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.0055` n `74` status `ready` deltaP `23.4281` edge `-0.0313` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.9399` n `154` status `ready` deltaP `17.9739` edge `0.021` maxDD `-2.3332`
- `news_risk_high->metal_4h` score `0.884` n `74` status `ready` deltaP `17.7282` edge `-0.0013` maxDD `-0.4576`
- `news_risk_high->unknown_1h` score `0.833` n `74` status `ready` deltaP `-3.8072` edge `0.1224` maxDD `-1.2083`
- `news_risk_high->fx_4h` score `0.8087` n `74` status `ready` deltaP `18.1979` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6988` n `74` status `ready` deltaP `12.3078` edge `0.002` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5201` n `154` status `ready` deltaP `11.5814` edge `0.0128` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.4666` n `166` status `ready` deltaP `14.0412` edge `0.0073` maxDD `-0.9622`
- `risk_on_high->metal_1h` score `0.4513` n `37` status `ready` deltaP `9.0266` edge `0.0016` maxDD `-0.2666`
- `risk_on_and_context->metal_1h` score `0.4513` n `37` status `ready` deltaP `9.0266` edge `0.0016` maxDD `-0.2666`
- `risk_on_high->commodity_1h` score `0.1277` n `37` status `ready` deltaP `5.8424` edge `-0.004` maxDD `-0.2782`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
