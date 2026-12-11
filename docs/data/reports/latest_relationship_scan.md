# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T03:22:40.839388+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10912`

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

- `market_context_high->unknown_24h` score `579.465` n `31` status `ready` deltaP `3.2929` edge `48.2668` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `75.9118` n `49` status `ready` deltaP `45.0041` edge `6.1376` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `62.1135` n `49` status `ready` deltaP `37.6083` edge `4.9254` maxDD `0.0`
- `market_context_high->equity_24h` score `28.7223` n `31` status `ready` deltaP `45.7539` edge `2.0885` maxDD `0.0`
- `news_risk_high->unknown_1h` score `25.8044` n `49` status `ready` deltaP `2.166` edge `2.1513` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `23.4119` n `31` status `ready` deltaP `34.3825` edge `1.7288` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.4917` n `31` status `ready` deltaP `54.4207` edge `1.5115` maxDD `0.0`
- `market_context_high->unknown_4h` score `16.1476` n `31` status `ready` deltaP `2.8718` edge `1.337` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.4836` n `49` status `ready` deltaP `39.6315` edge `1.0433` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3263` n `49` status `ready` deltaP `34.0125` edge `1.0206` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `13.9277` n `31` status `ready` deltaP `15.6426` edge `1.303` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.7746` n `49` status `ready` deltaP `30.8113` edge `0.7721` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.2073` n `31` status `ready` deltaP `31.8647` edge `0.6889` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.707` n `49` status `ready` deltaP `54.4583` edge `0.2001` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.4089` n `49` status `ready` deltaP `33.9547` edge `0.2733` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1672` n `49` status `ready` deltaP `44.523` edge `0.148` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0792` n `31` status `ready` deltaP `17.3604` edge `0.3362` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0928` n `49` status `ready` deltaP `44.4033` edge `0.064` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1832` n `31` status `ready` deltaP `26.8798` edge `0.1248` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.9126` n `31` status `ready` deltaP `19.3941` edge `0.1658` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
