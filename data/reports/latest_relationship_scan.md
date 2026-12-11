# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T10:07:37.203111+00:00`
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

- `market_context_high->unknown_24h` score `390.8177` n `31` status `ready` deltaP `1.3865` edge `32.5589` maxDD `0.0`
- `market_context_high->unknown_4h` score `339.1323` n `33` status `ready` deltaP `2.0002` edge `28.2582` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `71.5858` n `49` status `ready` deltaP `45.0041` edge `5.7771` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `57.6495` n `49` status `ready` deltaP `37.6083` edge `4.5534` maxDD `0.0`
- `market_context_high->equity_24h` score `30.2103` n `31` status `ready` deltaP `45.7539` edge `2.2125` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.0356` n `33` status `ready` deltaP `48.2077` edge `1.376` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `18.9479` n `31` status `ready` deltaP `34.3825` edge `1.3568` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.9716` n `49` status `ready` deltaP `39.6315` edge `1.1673` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1977` n `49` status `ready` deltaP `33.8601` edge `1.0109` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.745` n `49` status `ready` deltaP `31.1162` edge `0.7676` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `9.6017` n `31` status `ready` deltaP `15.6426` edge `0.9425` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `8.9095` n `33` status `ready` deltaP `27.282` edge `0.6113` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `8.1973` n `49` status `ready` deltaP `59.1377` edge `0.2931` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.1845` n `49` status `ready` deltaP `1.7169` edge `0.5193` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.4048` n `49` status `ready` deltaP `44.523` edge `0.1678` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.1965` n `49` status `ready` deltaP `33.9547` edge `0.2556` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1144` n `49` status `ready` deltaP `44.4033` edge `0.0658` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9403` n `33` status `ready` deltaP `12.4025` edge `0.2759` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4208` n `31` status `ready` deltaP `26.8798` edge `0.1446` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4233` n `49` status `ready` deltaP `30.5314` edge `0.0165` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
