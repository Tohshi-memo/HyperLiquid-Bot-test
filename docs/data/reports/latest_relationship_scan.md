# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T22:37:29.504636+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9132`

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

- `market_context_high->unknown_24h` score `503.5715` n `31` status `ready` deltaP `2.0833` edge `41.9504` maxDD `0.0`
- `market_context_high->unknown_4h` score `365.3347` n `33` status `ready` deltaP `1.3904` edge `30.4458` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `62.1626` n `49` status `ready` deltaP `44.9193` edge `4.9924` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `47.3091` n `49` status `ready` deltaP `36.9792` edge `3.6959` maxDD `0.0`
- `news_risk_high->unknown_1h` score `32.1479` n `49` status `ready` deltaP `0.5193` edge `2.6909` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.4673` n `31` status `ready` deltaP `43.5764` edge `2.1651` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.6467` n `33` status `ready` deltaP `44.3967` edge `1.119` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.2286` n `49` status `ready` deltaP `37.454` edge `1.1199` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `10.8088` n `49` status `ready` deltaP `30.0491` edge `0.7539` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `9.0545` n `49` status `ready` deltaP `62.0217` edge `0.3453` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.6076` n `31` status `ready` deltaP `33.7534` edge `0.4993` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.7293` n `49` status `ready` deltaP `27.0003` edge `0.4604` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.1882` n `49` status `ready` deltaP `33.8861` edge `0.3387` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1356` n `49` status `ready` deltaP `41.1423` edge `0.1679` maxDD `-0.1373`
- `market_context_high->crypto_alt_4h` score `4.8938` n `33` status `ready` deltaP `23.1661` edge `0.3041` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.2556` n `49` status `ready` deltaP `45.0131` edge `0.0735` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.2349` n `33` status `ready` deltaP `10.9055` edge `0.2271` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.1515` n `31` status `ready` deltaP `23.4991` edge `0.1447` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5803` n `49` status `ready` deltaP `32.2082` edge `0.0184` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.5785` n `31` status `ready` deltaP `12.4496` edge `0.1789` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
