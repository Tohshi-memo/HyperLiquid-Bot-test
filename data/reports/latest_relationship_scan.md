# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T16:22:33.174852+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10126`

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

- `market_context_high->unknown_24h` score `897.9731` n `33` status `ready` deltaP `2.0833` edge `74.8172` maxDD `0.0`
- `market_context_high->unknown_4h` score `423.6201` n `33` status `ready` deltaP `3.3721` edge `35.2897` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `87.4815` n `45` status `ready` deltaP `5.1596` edge `7.2711` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `71.2416` n `45` status `ready` deltaP `48.0903` edge `5.6162` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `52.206` n `45` status `ready` deltaP `36.2847` edge `4.1086` maxDD `0.0`
- `market_context_high->equity_24h` score `27.6074` n `33` status `ready` deltaP `40.2778` edge `2.0321` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.9936` n `45` status `ready` deltaP `33.6111` edge `1.0426` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.9113` n `33` status `ready` deltaP `39.5187` edge `1.0069` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.0572` n `45` status `ready` deltaP `30.0237` edge `0.7602` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `10.7744` n `33` status `ready` deltaP `33.2544` edge `0.6832` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.8575` n `45` status `ready` deltaP `49.132` edge `0.4595` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3938` n `45` status `ready` deltaP `58.3681` edge `0.3146` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `6.0318` n `45` status `ready` deltaP `25.7961` edge `0.4103` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1424` n `45` status `ready` deltaP `53.8516` edge `0.0823` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7516` n `45` status `ready` deltaP `37.7084` edge `0.1494` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.663` n `33` status `ready` deltaP `23.7759` edge `0.2808` maxDD `-2.0577`
- `market_context_high->fx_24h` score `2.7542` n `33` status `ready` deltaP `33.5701` edge `0.0429` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5181` n `45` status `ready` deltaP `31.7005` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3642` n `45` status `ready` deltaP `9.3779` edge `0.2629` maxDD `-8.2723`
- `market_context_high->index_24h` score `2.3143` n `33` status `ready` deltaP `15.6882` edge `0.127` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
