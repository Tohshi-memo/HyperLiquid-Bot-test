# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T15:52:30.486605+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10749`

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

- `market_context_high->unknown_24h` score `877.4903` n `31` status `ready` deltaP `3.2986` edge `73.1022` maxDD `0.0`
- `news_risk_high->unknown_24h` score `200.2007` n `49` status `ready` deltaP `3.2986` edge `16.6614` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.7566` n `49` status `ready` deltaP `44.9193` edge `6.5419` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.5517` n `49` status `ready` deltaP `38.5417` edge `5.4557` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.8502` n `31` status `ready` deltaP `35.3159` edge `2.2591` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.178` n `31` status `ready` deltaP `45.6597` edge `2.1271` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.9669` n `31` status `ready` deltaP `52.2866` edge `1.482` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.7725` n `31` status `ready` deltaP `15.5578` edge `1.7073` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.9393` n `49` status `ready` deltaP `39.5373` edge `1.0819` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8016` n `49` status `ready` deltaP `31.8784` edge `0.9911` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.3033` n `49` status `ready` deltaP `28.2198` edge `0.7501` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.736` n `31` status `ready` deltaP `29.2732` edge `0.6669` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.7412` n `49` status `ready` deltaP `39.268` edge `0.3489` maxDD `-0.5806`
- `market_context_high->unknown_4h` score `6.1597` n `31` status `ready` deltaP `2.5669` edge `0.5067` maxDD `-0.5073`
- `news_risk_high->index_24h` score `5.2051` n `49` status `ready` deltaP `44.4409` edge `0.1517` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0409` n `49` status `ready` deltaP `47.612` edge `0.1069` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0037` n `31` status `ready` deltaP `16.6119` edge `0.3349` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1258` n `49` status `ready` deltaP `44.8606` edge `0.0637` maxDD `-0.183`
- `market_context_high->index_24h` score `3.221` n `31` status `ready` deltaP `26.7977` edge `0.1285` maxDD `-0.432`
- `news_risk_high->unknown_1h` score `3.0008` n `49` status `ready` deltaP `2.166` edge `0.251` maxDD `-0.5632`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
