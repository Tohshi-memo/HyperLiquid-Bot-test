# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T17:07:34.104899+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5664`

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

- `news_risk_high->unknown_4h` score `969.3129` n `39` status `ready` deltaP `8.9236` edge `80.7238` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `580.5378` n `36` status `ready` deltaP `3.4722` edge `48.355` maxDD `0.0`
- `news_risk_high->unknown_24h` score `282.7743` n `39` status `ready` deltaP `-4.2201` edge `23.6024` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.7025` n `36` status `ready` deltaP `5.9381` edge `22.2048` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.1655` n `39` status `ready` deltaP `9.7843` edge `4.299` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.3194` n `36` status `ready` deltaP `19.618` edge `0.6285` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.047` n `36` status `ready` deltaP `13.368` edge `0.4396` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9266` n `36` status `ready` deltaP `29.8736` edge `0.0658` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8112` n `36` status `ready` deltaP `20.1389` edge `0.1852` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.6679` n `36` status `ready` deltaP `29.5139` edge `0.0501` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.4794` n `36` status `ready` deltaP `21.1806` edge `0.1031` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.9298` n `36` status `ready` deltaP `16.8402` edge `0.0904` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3747` n `36` status `ready` deltaP `16.2176` edge `0.0282` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2849` n `39` status `ready` deltaP `19.2034` edge `0.0132` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.1583` n `36` status `ready` deltaP `9.2818` edge `0.0668` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9245` n `39` status `ready` deltaP `16.0296` edge `0.0048` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.7345` n `39` status `ready` deltaP `20.3259` edge `-0.0151` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2577` n `39` status `ready` deltaP `8.5253` edge `0.0019` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.0965` n `36` status `ready` deltaP `-10.1288` edge `0.1535` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1014` n `39` status `ready` deltaP `4.581` edge `-0.0104` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
