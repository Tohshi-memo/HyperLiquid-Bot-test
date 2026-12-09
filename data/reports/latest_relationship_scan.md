# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T20:37:28.850254+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9429`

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

- `news_risk_high->crypto_major_24h` score `84.9921` n `50` status `ready` deltaP `51.0278` edge `6.9011` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `71.5318` n `50` status `ready` deltaP `45.7431` edge `5.685` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9789` n `31` status `ready` deltaP `52.5915` edge `1.5643` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.1945` n `50` status `ready` deltaP `46.2569` edge `1.3917` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.4003` n `50` status `ready` deltaP `30.5915` edge `1.0551` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.4299` n `50` status `ready` deltaP `31.0671` edge `0.825` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.8527` n `31` status `ready` deltaP `31.7123` edge `0.7437` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1659` n `50` status `ready` deltaP `39.8819` edge `0.3802` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1875` n `50` status `ready` deltaP `52.4167` edge `0.1804` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.1251` n `50` status `ready` deltaP `51.8194` edge `0.1692` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.3322` n `31` status `ready` deltaP `18.2586` edge `0.3513` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2182` n `50` status `ready` deltaP `45.2805` edge `0.0739` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.875` n `50` status `ready` deltaP `11.7425` edge `0.2897` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3512` n `50` status `ready` deltaP `29.8841` edge `0.015` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8467` n `50` status `ready` deltaP `8.0419` edge `0.1966` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.8443` n `31` status `ready` deltaP `23.3035` edge `0.0295` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.5845` n `31` status `ready` deltaP `19.7236` edge `0.0188` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5499` n `50` status `ready` deltaP `22.189` edge `0.0162` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4267` n `31` status `ready` deltaP `-0.7968` edge `0.1613` maxDD `-1.6343`
- `market_context_high->equity_4h` score `1.4037` n `31` status `ready` deltaP `15.2783` edge `0.0675` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
