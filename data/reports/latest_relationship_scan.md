# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T05:37:29.031458+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11132`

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

- `market_context_high->unknown_24h` score `470.1664` n `31` status `ready` deltaP `2.5997` edge `39.1632` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `74.2258` n `49` status `ready` deltaP `45.0041` edge `5.9971` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `60.3999` n `49` status `ready` deltaP `37.6083` edge `4.7826` maxDD `0.0`
- `news_risk_high->unknown_1h` score `31.2416` n `49` status `ready` deltaP `2.166` edge `2.6044` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.1039` n `31` status `ready` deltaP `45.7539` edge `2.1203` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.2427` n `31` status `ready` deltaP `53.9634` edge `1.4938` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `21.6983` n `31` status `ready` deltaP `34.3825` edge `1.586` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `18.8305` n `31` status `ready` deltaP `2.5669` edge `1.5626` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.8652` n `49` status `ready` deltaP `39.6315` edge `1.0751` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0773` n `49` status `ready` deltaP `33.5552` edge `1.0029` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `12.2417` n `31` status `ready` deltaP `15.6426` edge `1.1625` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.5966` n `49` status `ready` deltaP `30.5064` edge `0.7593` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0293` n `31` status `ready` deltaP `31.5598` edge `0.6761` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.2206` n `49` status `ready` deltaP `56.0181` edge `0.2325` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.2961` n `49` status `ready` deltaP `33.9547` edge `0.2639` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2296` n `49` status `ready` deltaP `44.523` edge `0.1532` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.42` n `32` status `ready` deltaP `14.5958` edge `0.2997` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1108` n `49` status `ready` deltaP `44.4033` edge `0.0655` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2456` n `31` status `ready` deltaP `26.8798` edge `0.13` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.6742` n `31` status `ready` deltaP `18.7844` edge `0.15` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
