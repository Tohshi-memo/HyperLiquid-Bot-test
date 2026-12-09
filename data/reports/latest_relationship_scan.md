# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T23:07:29.902917+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9296`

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

- `news_risk_high->crypto_major_24h` score `83.232` n `50` status `ready` deltaP `49.2917` edge `6.766` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `70.8454` n `50` status `ready` deltaP `44.5278` edge `5.6359` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.8127` n `31` status `ready` deltaP `52.1341` edge `1.5535` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.2053` n `50` status `ready` deltaP `46.2569` edge `1.3926` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2342` n `50` status `ready` deltaP `30.1341` edge `1.0443` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.2511` n `50` status `ready` deltaP `30.1524` edge `0.8162` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.674` n `31` status `ready` deltaP `30.7976` edge `0.7349` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1203` n `50` status `ready` deltaP `39.8819` edge `0.3764` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.2043` n `50` status `ready` deltaP `52.4167` edge `0.1818` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0663` n `50` status `ready` deltaP `51.8194` edge `0.1643` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0348` n `31` status `ready` deltaP `17.061` edge `0.3345` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1794` n `50` status `ready` deltaP `44.9756` edge `0.0727` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5775` n `50` status `ready` deltaP `10.5449` edge `0.2729` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.2588` n `50` status `ready` deltaP `28.9695` edge `0.0134` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.7519` n `31` status `ready` deltaP `22.3889` edge `0.0279` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.6068` n `50` status `ready` deltaP `7.1437` edge `0.1826` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5505` n `31` status `ready` deltaP `19.4187` edge `0.018` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.4062` n `50` status `ready` deltaP `21.4268` edge `0.0093` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3019` n `50` status `ready` deltaP `17.5808` edge `0.0182` maxDD `-0.1532`
- `market_context_high->equity_4h` score `1.2029` n `31` status `ready` deltaP `14.9734` edge `0.0528` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
