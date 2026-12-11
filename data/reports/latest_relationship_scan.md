# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T09:52:28.406592+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9967`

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

- `market_context_high->unknown_24h` score `390.7769` n `31` status `ready` deltaP `1.3865` edge `32.5555` maxDD `0.0`
- `market_context_high->unknown_4h` score `343.5903` n `33` status `ready` deltaP `2.0002` edge `28.6297` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `71.761` n `49` status `ready` deltaP `45.0041` edge `5.7917` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `57.8367` n `49` status `ready` deltaP `37.6083` edge `4.569` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1767` n `31` status `ready` deltaP `45.7539` edge `2.2097` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.0128` n `33` status `ready` deltaP `48.2077` edge `1.3741` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `19.1351` n `31` status `ready` deltaP `34.3825` edge `1.3724` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.938` n `49` status `ready` deltaP `39.6315` edge `1.1645` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1749` n `49` status `ready` deltaP `33.8601` edge `1.009` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7402` n `49` status `ready` deltaP `31.1162` edge `0.7672` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `9.7769` n `31` status `ready` deltaP `15.6426` edge `0.9571` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `8.9047` n `33` status `ready` deltaP `27.282` edge `0.6109` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `8.1523` n `49` status `ready` deltaP `58.9644` edge `0.2905` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.2361` n `49` status `ready` deltaP `1.7169` edge `0.5236` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.3964` n `49` status `ready` deltaP `44.523` edge `0.1671` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.1953` n `49` status `ready` deltaP `33.9547` edge `0.2555` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.118` n `49` status `ready` deltaP `44.4033` edge `0.0661` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9451` n `33` status `ready` deltaP `12.4025` edge `0.2763` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4124` n `31` status `ready` deltaP `26.8798` edge `0.1439` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4257` n `49` status `ready` deltaP `30.5314` edge `0.0167` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
