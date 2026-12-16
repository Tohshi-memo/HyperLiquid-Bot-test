# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T10:22:28.276575+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `779.7137` n `39` status `ready` deltaP `2.0638` edge `64.9696` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `67.5627` n `39` status `ready` deltaP `-2.8312` edge `5.6588` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.846` n `39` status `ready` deltaP `42.7217` edge `0.3627` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.795` n `39` status `ready` deltaP `22.0998` edge `0.0364` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1209` n `39` status `ready` deltaP `18.4686` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8553` n `39` status `ready` deltaP `15.4042` edge `0.0401` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4703` n `39` status `ready` deltaP `11.5193` edge `0.0092` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.3996` n `39` status `ready` deltaP `-5.5313` edge `0.0084` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6973` n `39` status `ready` deltaP `-7.6271` edge `0.0001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7417` n `39` status `ready` deltaP `-1.9001` edge `-0.0012` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-1.0162` n `39` status `ready` deltaP `10.4011` edge `-0.0225` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.7696` n `39` status `ready` deltaP `-5.8115` edge `-0.0365` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.8997` n `39` status `ready` deltaP `-15.3925` edge `0.0031` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.155` n `39` status `ready` deltaP `-9.4235` edge `-0.0918` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.2664` n `39` status `ready` deltaP `-18.0289` edge `0.0671` maxDD `-1.5283`
- `news_risk_high->fx_24h` score `-2.8137` n `39` status `ready` deltaP `-15.3713` edge `-0.0234` maxDD `-1.3545`
- `news_risk_high->equity_4h` score `-2.8221` n `39` status `ready` deltaP `-10.7489` edge `-0.0626` maxDD `-4.0731`
- `news_risk_high->crypto_alt_1h` score `-3.1532` n `39` status `ready` deltaP `-16.5554` edge `-0.0599` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.6604` n `39` status `ready` deltaP `-21.4079` edge `-0.0982` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.0666` n `39` status `ready` deltaP `-38.8889` edge `0.2491` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
