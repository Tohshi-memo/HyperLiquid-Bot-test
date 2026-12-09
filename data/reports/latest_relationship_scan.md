# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T21:22:42.627836+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9202`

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

- `news_risk_high->crypto_major_24h` score `84.3672` n `50` status `ready` deltaP `50.5069` edge `6.8525` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `71.2918` n `50` status `ready` deltaP `45.7431` edge `5.665` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9357` n `31` status `ready` deltaP `52.5915` edge `1.5607` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.1969` n `50` status `ready` deltaP `46.2569` edge `1.3919` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3572` n `50` status `ready` deltaP `30.5915` edge `1.0515` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.4119` n `50` status `ready` deltaP `31.0671` edge `0.8235` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.8347` n `31` status `ready` deltaP `31.7123` edge `0.7422` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1527` n `50` status `ready` deltaP `39.8819` edge `0.3791` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1911` n `50` status `ready` deltaP `52.4167` edge `0.1807` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.1071` n `50` status `ready` deltaP `51.8194` edge `0.1677` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2123` n `31` status `ready` deltaP `17.8095` edge `0.3443` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2158` n `50` status `ready` deltaP `45.2805` edge `0.0737` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.755` n `50` status `ready` deltaP `11.2934` edge `0.2827` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3098` n `50` status `ready` deltaP `29.4268` edge `0.0146` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8029` n `31` status `ready` deltaP `22.8462` edge `0.0291` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7627` n `50` status `ready` deltaP `7.7425` edge `0.1916` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5541` n `31` status `ready` deltaP `19.4187` edge `0.0183` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.4798` n `50` status `ready` deltaP `21.7317` edge `0.0134` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.3428` n `31` status `ready` deltaP `-1.0962` edge `0.1563` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3151` n `50` status `ready` deltaP `17.7305` edge `0.0183` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
