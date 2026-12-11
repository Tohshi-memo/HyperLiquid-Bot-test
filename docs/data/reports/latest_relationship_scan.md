# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T08:22:27.489815+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10464`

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

- `market_context_high->unknown_24h` score `391.5825` n `31` status `ready` deltaP `0.8666` edge `32.6261` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `72.6466` n `49` status `ready` deltaP `45.0041` edge `5.8655` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `58.7547` n `49` status `ready` deltaP `37.6083` edge `4.6455` maxDD `0.0`
- `market_context_high->equity_24h` score `29.8419` n `31` status `ready` deltaP `45.7539` edge `2.1818` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.1247` n `31` status `ready` deltaP `53.6585` edge `1.486` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `20.0531` n `31` status `ready` deltaP `34.3825` edge `1.4489` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.6032` n `49` status `ready` deltaP `39.6315` edge `1.1366` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `15.9032` n `49` status `ready` deltaP `1.8666` edge `1.3282` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `13.9593` n `49` status `ready` deltaP `33.2503` edge `0.9951` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `10.6625` n `31` status `ready` deltaP `15.6426` edge `1.0309` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.552` n `49` status `ready` deltaP `30.354` edge `0.7566` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9847` n `31` status `ready` deltaP `31.4074` edge `0.6734` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.8639` n `49` status `ready` deltaP `57.9245` edge `0.2734` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.3424` n `49` status `ready` deltaP `44.523` edge `0.1626` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2169` n `49` status `ready` deltaP `33.9547` edge `0.2573` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1264` n `49` status `ready` deltaP `44.4033` edge `0.0668` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.999` n `33` status `ready` deltaP `12.7019` edge `0.2788` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3584` n `31` status `ready` deltaP `26.8798` edge `0.1394` maxDD `-0.432`
- `market_context_high->unknown_4h` score `2.9705` n `31` status `ready` deltaP `1.9571` edge `0.245` maxDD `-0.5073`
- `market_context_high->equity_4h` score `2.7792` n `31` status `ready` deltaP `19.2417` edge `0.1557` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
