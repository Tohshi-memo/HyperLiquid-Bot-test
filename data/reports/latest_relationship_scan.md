# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T16:07:41.610553+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10769`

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

- `market_context_high->unknown_24h` score `879.1127` n `31` status `ready` deltaP `3.2986` edge `73.2374` maxDD `0.0`
- `news_risk_high->unknown_24h` score `201.8231` n `49` status `ready` deltaP `3.2986` edge `16.7966` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.7422` n `49` status `ready` deltaP `44.9193` edge `6.5407` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.4833` n `49` status `ready` deltaP `38.5417` edge `5.45` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.7818` n `31` status `ready` deltaP `35.3159` edge `2.2534` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.1552` n `31` status `ready` deltaP `45.6597` edge `2.1252` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.9309` n `31` status `ready` deltaP `52.2866` edge `1.479` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.7581` n `31` status `ready` deltaP `15.5578` edge `1.7061` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.9165` n `49` status `ready` deltaP `39.5373` edge `1.08` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.7656` n `49` status `ready` deltaP `31.8784` edge `0.9881` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.2613` n `49` status `ready` deltaP `28.2198` edge `0.7466` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.694` n `31` status `ready` deltaP `29.2732` edge `0.6634` maxDD `-2.0577`
- `market_context_high->unknown_4h` score `8.6269` n `31` status `ready` deltaP `2.5669` edge `0.7123` maxDD `-0.5073`
- `news_risk_high->commodity_24h` score `6.7093` n `49` status `ready` deltaP `39.0944` edge `0.3474` maxDD `-0.5806`
- `news_risk_high->unknown_1h` score `5.8724` n `49` status `ready` deltaP `2.166` edge `0.4903` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.2039` n `49` status `ready` deltaP `44.4409` edge `0.1516` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0505` n `49` status `ready` deltaP `47.612` edge `0.1077` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9905` n `31` status `ready` deltaP `16.4622` edge `0.3348` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1234` n `49` status `ready` deltaP `44.8606` edge `0.0635` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2198` n `31` status `ready` deltaP `26.7977` edge `0.1284` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
