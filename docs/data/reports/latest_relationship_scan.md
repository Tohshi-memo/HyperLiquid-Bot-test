# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T12:37:31.601170+00:00`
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

- `market_context_high->unknown_24h` score `991.4778` n `32` status `ready` deltaP `3.4722` edge `82.6` maxDD `0.0`
- `news_risk_high->unknown_4h` score `853.8566` n `39` status `ready` deltaP `4.6553` edge `71.1309` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `632.8515` n `39` status `ready` deltaP `-4.2201` edge `52.7755` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `301.0758` n `33` status `ready` deltaP `9.3173` edge `25.0338` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `216.8548` n `33` status `ready` deltaP `5.6569` edge `18.0527` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.0919` n `32` status `ready` deltaP `26.9097` edge `1.2276` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.8743` n `32` status `ready` deltaP `25.0` edge `1.0678` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.955` n `32` status `ready` deltaP `23.6111` edge `0.5907` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.1665` n `32` status `ready` deltaP `27.7778` edge `0.2038` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.0745` n `32` status `ready` deltaP `39.4097` edge `0.2947` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.278` n `32` status `ready` deltaP `31.7708` edge `0.0859` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `3.0172` n `39` status `ready` deltaP `31.9578` edge `0.2` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.6056` n `33` status `ready` deltaP `26.3201` edge `0.0647` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4149` n `39` status `ready` deltaP `19.5083` edge `0.022` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2811` n `33` status `ready` deltaP `16.8376` edge `0.0923` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1766` n `39` status `ready` deltaP `18.9259` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0698` n `33` status `ready` deltaP `18.6128` edge `0.0355` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.5826` n `33` status `ready` deltaP `11.3498` edge `0.0284` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4105` n `39` status `ready` deltaP `9.6115` edge `0.0217` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3278` n `39` status `ready` deltaP `9.2738` edge `0.0059` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
