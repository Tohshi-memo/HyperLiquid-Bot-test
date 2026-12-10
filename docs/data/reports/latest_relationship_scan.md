# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T22:22:29.171784+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10726`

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

- `market_context_high->unknown_24h` score `813.8706` n `31` status `ready` deltaP `3.2929` edge `67.8006` maxDD `0.0`
- `news_risk_high->unknown_24h` score `136.581` n `49` status `ready` deltaP `3.2929` edge `11.3598` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `79.7902` n `49` status `ready` deltaP `45.0041` edge `6.4608` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `66.5823` n `49` status `ready` deltaP `37.6083` edge `5.2978` maxDD `0.0`
- `market_context_high->unknown_4h` score `31.5928` n `31` status `ready` deltaP `2.8718` edge `2.6241` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.8723` n `31` status `ready` deltaP `45.7539` edge `2.101` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `27.8807` n `31` status `ready` deltaP `34.3825` edge `2.1012` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `22.8608` n `49` status `ready` deltaP `2.166` edge `1.906` maxDD `-0.5632`
- `market_context_high->crypto_major_4h` score `22.8133` n `31` status `ready` deltaP `54.4207` edge `1.5383` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `17.8061` n `31` status `ready` deltaP `15.6426` edge `1.6262` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.6336` n `49` status `ready` deltaP `39.6315` edge `1.0558` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6479` n `49` status `ready` deltaP `34.0125` edge `1.0474` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9376` n `49` status `ready` deltaP `30.6589` edge `0.7867` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3703` n `31` status `ready` deltaP `31.7123` edge `0.7035` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.8514` n `49` status `ready` deltaP `34.8212` edge `0.3044` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.8207` n `49` status `ready` deltaP `51.1654` edge `0.1482` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1876` n `49` status `ready` deltaP `44.523` edge `0.1497` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.1093` n `31` status `ready` deltaP `16.9113` edge `0.3417` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0494` n `49` status `ready` deltaP `44.2509` edge `0.0614` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.456` n `31` status `ready` deltaP `19.2417` edge `0.2121` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
