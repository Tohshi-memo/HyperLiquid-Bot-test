# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T19:37:24.002556+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3966`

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

- `market_context_high->unknown_4h` score `991.4363` n `51` status `ready` deltaP `3.6585` edge `82.5953` maxDD `0.0`
- `market_context_high->unknown_1h` score `241.5255` n `51` status `ready` deltaP `3.264` edge `20.114` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `65.1468` n `51` status `ready` deltaP `66.8403` edge `4.9833` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.1999` n `51` status `ready` deltaP `64.5833` edge `4.3361` maxDD `0.0`
- `market_context_high->equity_24h` score `27.1145` n `51` status `ready` deltaP `36.1111` edge `2.0188` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.9931` n `51` status `ready` deltaP `51.7815` edge `1.7962` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.9623` n `51` status `ready` deltaP `47.4923` edge `1.4047` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7991` n `51` status `ready` deltaP `33.7937` edge `0.4525` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1412` n `51` status `ready` deltaP `40.7067` edge `0.6083` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.759` n `51` status `ready` deltaP `36.6319` edge `0.2357` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.0346` n `51` status `ready` deltaP `11.3391` edge `0.3056` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8242` n `51` status `ready` deltaP `18.2389` edge `0.0581` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5759` n `51` status `ready` deltaP `8.031` edge `0.245` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.5872` n `51` status `ready` deltaP `7.2722` edge `0.0767` maxDD `-1.0997`
- `news_risk_high->crypto_major_1h` score `0.5169` n `30` status `ready` deltaP `3.1038` edge `0.1534` maxDD `-6.9591`
- `market_context_high->fx_1h` score `0.3156` n `51` status `ready` deltaP `8.031` edge `0.0011` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.1657` n `30` status `ready` deltaP `5.7685` edge `0.0018` maxDD `-0.116`
- `market_context_high->fx_4h` score `-0.3351` n `51` status `ready` deltaP `7.9717` edge `-0.0107` maxDD `-1.2965`
- `news_risk_high->equity_1h` score `-0.3606` n `30` status `ready` deltaP `-4.7904` edge `0.0425` maxDD `-1.5824`
- `news_risk_high->commodity_1h` score `-0.3699` n `30` status `ready` deltaP `-3.9721` edge `0.0018` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
