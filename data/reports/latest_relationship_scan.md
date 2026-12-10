# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T16:37:29.531280+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10807`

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

- `market_context_high->unknown_24h` score `882.4295` n `31` status `ready` deltaP `3.2986` edge `73.5138` maxDD `0.0`
- `news_risk_high->unknown_24h` score `205.1399` n `49` status `ready` deltaP `3.2986` edge `17.073` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.6762` n `49` status `ready` deltaP `44.9193` edge `6.5352` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.3309` n `49` status `ready` deltaP `38.5417` edge `5.4373` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.6294` n `31` status `ready` deltaP `35.3159` edge `2.2407` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.0856` n `31` status `ready` deltaP `45.6597` edge `2.1194` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8493` n `31` status `ready` deltaP `52.2866` edge `1.4722` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6921` n `31` status `ready` deltaP `15.5578` edge `1.7006` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.8469` n `49` status `ready` deltaP `39.5373` edge `1.0742` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.684` n `49` status `ready` deltaP `31.8784` edge `0.9813` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `11.1433` n `31` status `ready` deltaP `2.5669` edge `0.922` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.1785` n `49` status `ready` deltaP `28.2198` edge `0.7397` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.6112` n `31` status `ready` deltaP `29.2732` edge `0.6565` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.6395` n `49` status `ready` deltaP `38.7472` edge `0.3439` maxDD `-0.5806`
- `news_risk_high->unknown_1h` score `6.0008` n `49` status `ready` deltaP `2.166` edge `0.501` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.1991` n `49` status `ready` deltaP `44.4409` edge `0.1512` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0721` n `49` status `ready` deltaP `47.612` edge `0.1095` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9462` n `31` status `ready` deltaP `16.3125` edge `0.3321` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1064` n `49` status `ready` deltaP `44.7082` edge `0.0631` maxDD `-0.183`
- `market_context_high->index_24h` score `3.215` n `31` status `ready` deltaP `26.7977` edge `0.128` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
