# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T19:07:29.041538+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `465.3887` n `31` status `ready` deltaP `2.0833` edge `38.7685` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.4039` n `33` status `ready` deltaP `1.3904` edge `29.0349` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `64.2962` n `49` status `ready` deltaP `44.9193` edge `5.1702` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `49.716` n `49` status `ready` deltaP `37.5` edge `3.893` maxDD `0.0`
- `market_context_high->equity_24h` score `30.0308` n `31` status `ready` deltaP `44.9653` edge `2.2028` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `18.8387` n `33` status `ready` deltaP `45.9211` edge `1.2915` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.7921` n `49` status `ready` deltaP `38.8429` edge `1.1576` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.0008` n `49` status `ready` deltaP `31.5735` edge `0.9264` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.7054` n `49` status `ready` deltaP `0.9684` edge `1.0677` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `11.0144` n `31` status `ready` deltaP `34.2742` edge `0.6964` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.2943` n `49` status `ready` deltaP `64.105` edge `0.3514` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `9.1413` n `49` status `ready` deltaP `27.915` edge `0.6553` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `7.3058` n `33` status `ready` deltaP `24.0808` edge `0.499` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.8138` n `49` status `ready` deltaP `33.8861` edge `0.3075` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.384` n `49` status `ready` deltaP `43.5728` edge `0.1724` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2558` n `49` status `ready` deltaP `45.1655` edge `0.0725` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7544` n `33` status `ready` deltaP `11.8037` edge `0.2644` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4` n `31` status `ready` deltaP `25.9296` edge `0.1492` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8184` n `31` status `ready` deltaP `14.5329` edge `0.185` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.646` n `49` status `ready` deltaP `32.9704` edge `0.0188` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
