# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T16:52:37.270298+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10811`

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

- `market_context_high->unknown_24h` score `884.0711` n `31` status `ready` deltaP `3.2986` edge `73.6506` maxDD `0.0`
- `news_risk_high->unknown_24h` score `206.7815` n `49` status `ready` deltaP `3.2986` edge `17.2098` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.633` n `49` status `ready` deltaP `44.9193` edge `6.5316` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.2529` n `49` status `ready` deltaP `38.5417` edge `5.4308` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.5514` n `31` status `ready` deltaP `35.3159` edge `2.2342` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.0544` n `31` status `ready` deltaP `45.6597` edge `2.1168` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8217` n `31` status `ready` deltaP `52.2866` edge `1.4699` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6489` n `31` status `ready` deltaP `15.5578` edge `1.697` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.8157` n `49` status `ready` deltaP `39.5373` edge `1.0716` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.6564` n `49` status `ready` deltaP `31.8784` edge `0.979` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `13.5853` n `31` status `ready` deltaP `2.5669` edge `1.1255` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.1569` n `49` status `ready` deltaP `28.2198` edge `0.7379` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.5896` n `31` status `ready` deltaP `29.2732` edge `0.6547` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.6052` n `49` status `ready` deltaP `38.5736` edge `0.3422` maxDD `-0.5806`
- `news_risk_high->unknown_1h` score `5.96` n `49` status `ready` deltaP `2.0163` edge `0.4986` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.1955` n `49` status `ready` deltaP `44.4409` edge `0.1509` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0841` n `49` status `ready` deltaP `47.612` edge `0.1105` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9078` n `31` status `ready` deltaP `16.1628` edge `0.3299` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0906` n `49` status `ready` deltaP `44.5558` edge `0.0628` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2114` n `31` status `ready` deltaP `26.7977` edge `0.1277` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
