# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T20:12:48.782722+00:00`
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

- `market_context_high->unknown_24h` score `471.0215` n `31` status `ready` deltaP `2.0833` edge `39.2379` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.2359` n `33` status `ready` deltaP `1.3904` edge `29.0209` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `63.6194` n `49` status `ready` deltaP `44.9193` edge `5.1138` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `48.9756` n `49` status `ready` deltaP `37.5` edge `3.8313` maxDD `0.0`
- `market_context_high->equity_24h` score `29.8837` n `31` status `ready` deltaP `44.7917` edge `2.1917` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `18.1167` n `33` status `ready` deltaP `45.3114` edge `1.2354` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.6451` n `49` status `ready` deltaP `38.6693` edge `1.1465` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `12.6118` n `49` status `ready` deltaP `0.669` edge `1.0619` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `12.2788` n `49` status `ready` deltaP `30.9638` edge `0.8703` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `10.274` n `31` status `ready` deltaP `34.2742` edge `0.6347` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.2557` n `49` status `ready` deltaP `63.7578` edge `0.3505` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `8.3667` n `49` status `ready` deltaP `27.4577` edge `0.5938` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `6.5312` n `33` status `ready` deltaP `23.6235` edge `0.4375` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.9134` n `49` status `ready` deltaP `33.8861` edge `0.3158` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3153` n `49` status `ready` deltaP `42.8784` edge `0.1713` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.234` n `49` status `ready` deltaP `45.0131` edge `0.0717` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7004` n `33` status `ready` deltaP `11.8037` edge `0.2599` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3312` n `31` status `ready` deltaP `25.2352` edge `0.1481` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7798` n `31` status `ready` deltaP `14.1857` edge `0.1841` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.646` n `49` status `ready` deltaP `32.9704` edge `0.0188` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
