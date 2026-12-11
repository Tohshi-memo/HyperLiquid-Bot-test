# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T01:52:30.772224+00:00`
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

- `market_context_high->unknown_24h` score `650.877` n `31` status `ready` deltaP `3.2929` edge `54.2178` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `77.2726` n `49` status `ready` deltaP `45.0041` edge `6.251` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `63.5775` n `49` status `ready` deltaP `37.6083` edge `5.0474` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8159` n `31` status `ready` deltaP `45.7539` edge `2.0963` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `24.8759` n `31` status `ready` deltaP `34.3825` edge `1.8508` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.5937` n `31` status `ready` deltaP `54.4207` edge `1.52` maxDD `0.0`
- `news_risk_high->unknown_1h` score `16.7336` n `49` status `ready` deltaP `1.8666` edge `1.3974` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `15.5772` n `49` status `ready` deltaP `39.6315` edge `1.0511` maxDD `-0.7099`
- `market_context_high->crypto_major_24h` score `15.2885` n `31` status `ready` deltaP `15.6426` edge `1.4164` maxDD `-16.7312`
- `news_risk_high->crypto_major_4h` score `14.4283` n `49` status `ready` deltaP `34.0125` edge `1.0291` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `11.0392` n `31` status `ready` deltaP `2.8718` edge `0.9113` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.8068` n `49` status `ready` deltaP `30.6589` edge `0.7758` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.2395` n `31` status `ready` deltaP `31.7123` edge `0.6926` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.4354` n `49` status `ready` deltaP `53.4185` edge `0.1844` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.5193` n `49` status `ready` deltaP `33.9547` edge `0.2825` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1708` n `49` status `ready` deltaP `44.523` edge `0.1483` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0432` n `31` status `ready` deltaP `17.061` edge `0.3352` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.082` n `49` status `ready` deltaP `44.4033` edge `0.0631` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1868` n `31` status `ready` deltaP `26.8798` edge `0.1251` maxDD `-0.432`
- `market_context_high->equity_4h` score `3.1634` n `31` status `ready` deltaP `19.3941` edge `0.1867` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
