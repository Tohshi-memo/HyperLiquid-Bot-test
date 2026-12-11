# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T22:07:41.690277+00:00`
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

- `market_context_high->unknown_24h` score `497.8739` n `31` status `ready` deltaP `2.0833` edge `41.4756` maxDD `0.0`
- `market_context_high->unknown_4h` score `359.8399` n `33` status `ready` deltaP `1.3904` edge `29.9879` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `62.4074` n `49` status `ready` deltaP `44.9193` edge `5.0128` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `47.5966` n `49` status `ready` deltaP `37.1528` edge `3.7187` maxDD `0.0`
- `market_context_high->equity_24h` score `29.5575` n `31` status `ready` deltaP `43.9236` edge `2.1703` maxDD `0.0`
- `news_risk_high->unknown_1h` score `26.7731` n `49` status `ready` deltaP `0.5193` edge `2.243` maxDD `-0.5632`
- `market_context_high->crypto_major_4h` score `16.9807` n `33` status `ready` deltaP `44.7016` edge `1.1448` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.3188` n `49` status `ready` deltaP `37.8012` edge `1.1251` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.1428` n `49` status `ready` deltaP `30.354` edge `0.7797` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `9.1002` n `49` status `ready` deltaP `62.3689` edge `0.3468` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.8951` n `31` status `ready` deltaP `33.927` edge `0.5221` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `7.0581` n `49` status `ready` deltaP `27.0003` edge `0.4878` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.1318` n `49` status `ready` deltaP `33.8861` edge `0.334` maxDD `-0.5806`
- `market_context_high->crypto_alt_4h` score `5.2226` n `33` status `ready` deltaP `23.1661` edge `0.3315` maxDD `-2.0577`
- `news_risk_high->index_24h` score `5.1718` n `49` status `ready` deltaP `41.4895` edge `0.1686` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2484` n `49` status `ready` deltaP `45.0131` edge `0.0729` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.5337` n `33` status `ready` deltaP `11.2049` edge `0.25` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.1877` n `31` status `ready` deltaP `23.8463` edge `0.1454` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.6243` n `31` status `ready` deltaP `12.7968` edge `0.1804` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.5925` n `49` status `ready` deltaP `32.3606` edge `0.0184` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
