# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T10:52:34.673755+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `news_risk_high->unknown_4h` score `781.2151` n `39` status `ready` deltaP `2.2162` edge `65.0937` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `69.1419` n `39` status `ready` deltaP `-2.8312` edge `5.7904` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.8185` n `39` status `ready` deltaP `42.3745` edge `0.3615` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.8362` n `39` status `ready` deltaP `22.4047` edge `0.0378` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1221` n `39` status `ready` deltaP `18.4686` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8702` n `39` status `ready` deltaP `15.5566` edge `0.041` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4874` n `39` status `ready` deltaP `11.8187` edge `0.0094` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.4105` n `39` status `ready` deltaP `-5.681` edge `0.008` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6973` n `39` status `ready` deltaP `-7.6271` edge `0.0001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7142` n `39` status `ready` deltaP `-1.6007` edge `-0.0009` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-0.9457` n `39` status `ready` deltaP `10.706` edge `-0.0155` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.724` n `39` status `ready` deltaP `-5.5121` edge `-0.0347` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.8693` n `39` status `ready` deltaP `-15.0876` edge `0.0036` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.1597` n `39` status `ready` deltaP `-9.4235` edge `-0.0924` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.2314` n `39` status `ready` deltaP `-17.6816` edge `0.0677` maxDD `-1.5283`
- `news_risk_high->equity_4h` score `-2.7209` n `39` status `ready` deltaP `-10.4441` edge `-0.0562` maxDD `-4.0731`
- `news_risk_high->fx_24h` score `-2.8173` n `39` status `ready` deltaP `-15.3713` edge `-0.0237` maxDD `-1.3545`
- `news_risk_high->crypto_alt_1h` score `-3.1952` n `39` status `ready` deltaP `-16.8548` edge `-0.0614` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.5952` n `39` status `ready` deltaP `-21.1031` edge `-0.0948` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.0606` n `39` status `ready` deltaP `-38.8889` edge `0.2496` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
