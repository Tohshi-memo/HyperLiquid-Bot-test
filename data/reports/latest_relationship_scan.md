# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T22:22:33.183020+00:00`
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

- `market_context_high->unknown_24h` score `502.8887` n `31` status `ready` deltaP `2.0833` edge `41.8935` maxDD `0.0`
- `market_context_high->unknown_4h` score `362.8831` n `33` status `ready` deltaP `1.3904` edge `30.2415` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `62.2886` n `49` status `ready` deltaP `44.9193` edge `5.0029` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `47.4634` n `49` status `ready` deltaP `37.1528` edge `3.7076` maxDD `0.0`
- `news_risk_high->unknown_1h` score `29.7599` n `49` status `ready` deltaP `0.5193` edge `2.4919` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.5148` n `31` status `ready` deltaP `43.75` edge `2.1679` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.8113` n `33` status `ready` deltaP `44.5492` edge `1.1317` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.2761` n `49` status `ready` deltaP `37.6276` edge `1.1227` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `10.9734` n `49` status `ready` deltaP `30.2016` edge `0.7666` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `9.0779` n `49` status `ready` deltaP `62.1953` edge `0.3461` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.7619` n `31` status `ready` deltaP `33.927` edge `0.511` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.8937` n `49` status `ready` deltaP `27.0003` edge `0.4741` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.1594` n `49` status `ready` deltaP `33.8861` edge `0.3363` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1543` n `49` status `ready` deltaP `41.3159` edge `0.1683` maxDD `-0.1373`
- `market_context_high->crypto_alt_4h` score `5.0582` n `33` status `ready` deltaP `23.1661` edge `0.3178` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.252` n `49` status `ready` deltaP `45.0131` edge `0.0732` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.4161` n `33` status `ready` deltaP `11.0552` edge `0.2412` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.1702` n `31` status `ready` deltaP `23.6727` edge `0.1451` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.602` n `31` status `ready` deltaP `12.6232` edge `0.1797` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.5803` n `49` status `ready` deltaP `32.2082` edge `0.0184` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
