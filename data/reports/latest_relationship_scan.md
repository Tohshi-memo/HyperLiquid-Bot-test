# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T12:37:40.833274+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10361`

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

- `market_context_high->unknown_24h` score `841.1063` n `31` status `ready` deltaP `3.2986` edge `70.0702` maxDD `0.0`
- `news_risk_high->unknown_24h` score `163.8167` n `49` status `ready` deltaP `3.2986` edge `13.6294` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0937` n `49` status `ready` deltaP `43.8776` edge `6.4936` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8106` n `49` status `ready` deltaP `39.0625` edge `5.4738` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.109` n `31` status `ready` deltaP `35.8367` edge `2.2772` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.546` n `31` status `ready` deltaP `46.1806` edge `2.1543` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.6863` n `31` status `ready` deltaP `52.439` edge `1.4576` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.1096` n `31` status `ready` deltaP `14.5161` edge `1.659` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.3074` n `49` status `ready` deltaP `40.0582` edge `1.1091` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.521` n `49` status `ready` deltaP `32.0308` edge `0.9667` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.2979` n `49` status `ready` deltaP `28.6772` edge `0.7466` maxDD `-3.0365`
- `news_risk_high->unknown_1h` score `9.9645` n `49` status `ready` deltaP `1.5672` edge `0.8353` maxDD `-0.5632`
- `market_context_high->crypto_alt_4h` score `9.7306` n `31` status `ready` deltaP `29.7306` edge `0.6634` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.0912` n `49` status `ready` deltaP `41.0041` edge `0.3665` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3395` n `49` status `ready` deltaP `45.6561` edge `0.1548` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1215` n `49` status `ready` deltaP `47.9592` edge `0.1113` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.4483` n `31` status `ready` deltaP `15.564` edge `0.2956` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1942` n `49` status `ready` deltaP `44.8606` edge `0.0694` maxDD `-0.183`
- `market_context_high->index_24h` score `3.3554` n `31` status `ready` deltaP `28.0129` edge `0.1316` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3347` n `49` status `ready` deltaP `29.7692` edge `0.0142` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
