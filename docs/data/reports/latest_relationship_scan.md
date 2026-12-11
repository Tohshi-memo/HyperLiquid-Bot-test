# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T07:22:26.681005+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11214`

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

- `market_context_high->unknown_24h` score `395.1233` n `31` status `ready` deltaP `1.3865` edge `32.9177` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `73.1734` n `49` status `ready` deltaP `45.0041` edge `5.9094` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `59.3031` n `49` status `ready` deltaP `37.6083` edge `4.6912` maxDD `0.0`
- `news_risk_high->unknown_1h` score `34.9436` n `49` status `ready` deltaP `2.0163` edge `2.9139` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.5503` n `31` status `ready` deltaP `45.7539` edge `2.1575` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.1067` n `31` status `ready` deltaP `53.6585` edge `1.4845` maxDD `0.0`
- `market_context_high->unknown_4h` score `21.9739` n `31` status `ready` deltaP `2.1096` edge `1.8276` maxDD `-0.5073`
- `market_context_high->crypto_alt_24h` score `20.6015` n `31` status `ready` deltaP `34.3825` edge `1.4946` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.3116` n `49` status `ready` deltaP `39.6315` edge `1.1123` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9413` n `49` status `ready` deltaP `33.2503` edge `0.9936` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `11.1893` n `31` status `ready` deltaP `15.6426` edge `1.0748` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.5304` n `49` status `ready` deltaP `30.354` edge `0.7548` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9631` n `31` status `ready` deltaP `31.4074` edge `0.6716` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.6392` n `49` status `ready` deltaP `57.2313` edge `0.2593` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.2992` n `49` status `ready` deltaP `44.523` edge `0.159` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2421` n `49` status `ready` deltaP `33.9547` edge `0.2594` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1168` n `49` status `ready` deltaP `44.4033` edge `0.066` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0182` n `33` status `ready` deltaP `12.7019` edge `0.2804` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3152` n `31` status `ready` deltaP `26.8798` edge `0.1358` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.6536` n `31` status `ready` deltaP `18.632` edge `0.1493` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
