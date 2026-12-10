# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T16:22:33.382262+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10787`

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

- `market_context_high->unknown_24h` score `880.7819` n `31` status `ready` deltaP `3.2986` edge `73.3765` maxDD `0.0`
- `news_risk_high->unknown_24h` score `203.4923` n `49` status `ready` deltaP `3.2986` edge `16.9357` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.711` n `49` status `ready` deltaP `44.9193` edge `6.5381` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.3993` n `49` status `ready` deltaP `38.5417` edge `5.443` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.6978` n `31` status `ready` deltaP `35.3159` edge `2.2464` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.1132` n `31` status `ready` deltaP `45.6597` edge `2.1217` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8757` n `31` status `ready` deltaP `52.2866` edge `1.4744` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.7269` n `31` status `ready` deltaP `15.5578` edge `1.7035` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.8745` n `49` status `ready` deltaP `39.5373` edge `1.0765` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.7104` n `49` status `ready` deltaP `31.8784` edge `0.9835` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.2061` n `49` status `ready` deltaP `28.2198` edge `0.742` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.6388` n `31` status `ready` deltaP `29.2732` edge `0.6588` maxDD `-2.0577`
- `market_context_high->unknown_4h` score `8.6821` n `31` status `ready` deltaP `2.5669` edge `0.7169` maxDD `-0.5073`
- `news_risk_high->commodity_24h` score `6.6738` n `49` status `ready` deltaP `38.9208` edge `0.3456` maxDD `-0.5806`
- `news_risk_high->unknown_1h` score `5.966` n `49` status `ready` deltaP `2.166` edge `0.4981` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.2003` n `49` status `ready` deltaP `44.4409` edge `0.1513` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0601` n `49` status `ready` deltaP `47.612` edge `0.1085` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9737` n `31` status `ready` deltaP `16.4622` edge `0.3334` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1222` n `49` status `ready` deltaP `44.8606` edge `0.0634` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2162` n `31` status `ready` deltaP `26.7977` edge `0.1281` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
