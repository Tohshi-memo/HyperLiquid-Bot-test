# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T22:07:30.409412+00:00`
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

- `market_context_high->unknown_24h` score `825.003` n `31` status `ready` deltaP `3.2929` edge `68.7283` maxDD `0.0`
- `news_risk_high->unknown_24h` score `147.7134` n `49` status `ready` deltaP `3.2929` edge `12.2875` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `79.885` n `49` status `ready` deltaP `45.0041` edge `6.4687` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `66.6915` n `49` status `ready` deltaP `37.6083` edge `5.3069` maxDD `0.0`
- `market_context_high->unknown_4h` score `30.9484` n `31` status `ready` deltaP `2.8718` edge `2.5704` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.8639` n `31` status `ready` deltaP `45.7539` edge `2.1003` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `27.9899` n `31` status `ready` deltaP `34.3825` edge `2.1103` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `25.9904` n `49` status `ready` deltaP `2.166` edge `2.1668` maxDD `-0.5632`
- `market_context_high->crypto_major_4h` score `22.8085` n `31` status `ready` deltaP `54.4207` edge `1.5379` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `17.9009` n `31` status `ready` deltaP `15.6426` edge `1.6341` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.6252` n `49` status `ready` deltaP `39.6315` edge `1.0551` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6431` n `49` status `ready` deltaP `34.0125` edge `1.047` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9376` n `49` status `ready` deltaP `30.6589` edge `0.7867` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3703` n `31` status `ready` deltaP `31.7123` edge `0.7035` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.8845` n `49` status `ready` deltaP `34.9945` edge `0.306` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.7709` n `49` status `ready` deltaP `50.9921` edge `0.1452` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1864` n `49` status `ready` deltaP `44.523` edge `0.1496` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.1069` n `31` status `ready` deltaP `16.9113` edge `0.3415` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0348` n `49` status `ready` deltaP `44.0984` edge `0.0612` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.4114` n `31` status `ready` deltaP `19.0893` edge `0.2094` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
