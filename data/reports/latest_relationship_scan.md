# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T18:07:25.748955+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10328`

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

- `market_context_high->unknown_24h` score `912.9498` n `33` status `ready` deltaP `2.2569` edge `76.0641` maxDD `0.0`
- `market_context_high->unknown_4h` score `267.5698` n `39` status `ready` deltaP `3.8383` edge `22.2824` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `116.3984` n `40` status `ready` deltaP `4.3263` edge `9.6864` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.2304` n `40` status `ready` deltaP `48.0903` edge `5.4486` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.2718` n `40` status `ready` deltaP `36.6319` edge `3.9451` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9129` n `33` status `ready` deltaP `40.4514` edge `2.0564` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.0048` n `40` status `ready` deltaP `32.9514` edge `0.9646` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `11.905` n `33` status `ready` deltaP `33.6016` edge `0.7751` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `11.5897` n `39` status `ready` deltaP `28.3928` edge `0.8264` maxDD `-2.3237`
- `news_risk_high->crypto_major_4h` score `10.7958` n `40` status `ready` deltaP `28.8415` edge `0.7463` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.7229` n `40` status `ready` deltaP `47.5694` edge `0.4587` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3895` n `40` status `ready` deltaP `58.0903` edge `0.3161` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `5.445` n `39` status `ready` deltaP `27.5055` edge `0.3211` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.1059` n `40` status `ready` deltaP `53.1707` edge `0.0838` maxDD `-0.0221`
- `news_risk_high->crypto_alt_4h` score `4.9456` n `40` status `ready` deltaP `23.0183` edge `0.3383` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.799` n `40` status `ready` deltaP `38.6458` edge `0.1471` maxDD `-0.0523`
- `market_context_high->fx_24h` score `2.861` n `33` status `ready` deltaP `34.7854` edge `0.0437` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.7395` n `40` status `ready` deltaP `34.6037` edge `0.0157` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4391` n `33` status `ready` deltaP `16.9034` edge `0.1293` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `2.2661` n `33` status `ready` deltaP `14.757` edge `0.3371` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
