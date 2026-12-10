# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T10:52:33.093075+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10381`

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

- `market_context_high->unknown_24h` score `829.7135` n `31` status `ready` deltaP `3.2986` edge `69.1208` maxDD `0.0`
- `news_risk_high->unknown_24h` score `152.4239` n `49` status `ready` deltaP `3.2986` edge `12.68` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0332` n `49` status `ready` deltaP `44.0512` edge `6.4874` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.9241` n `49` status `ready` deltaP `39.2361` edge `5.4821` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.2225` n `31` status `ready` deltaP `36.0103` edge `2.2855` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.9808` n `31` status `ready` deltaP `46.875` edge `2.1859` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.0804` n `31` status `ready` deltaP `51.5244` edge `1.4132` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.0491` n `31` status `ready` deltaP `14.6897` edge `1.6528` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.7421` n `49` status `ready` deltaP `40.7526` edge `1.1407` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.915` n `49` status `ready` deltaP `31.1162` edge `0.9223` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `11.6157` n `49` status `ready` deltaP `1.5672` edge `0.9729` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.6269` n `49` status `ready` deltaP `27.6101` edge `0.6978` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.0596` n `31` status `ready` deltaP `28.6635` edge `0.6146` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.197` n `49` status `ready` deltaP `41.3513` edge `0.373` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4715` n `49` status `ready` deltaP `46.8714` edge `0.1577` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3169` n `49` status `ready` deltaP `48.8273` edge `0.1218` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.663` n `31` status `ready` deltaP `16.3125` edge `0.3085` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2742` n `49` status `ready` deltaP `45.4704` edge `0.072` maxDD `-0.183`
- `market_context_high->index_24h` score `3.4875` n `31` status `ready` deltaP `29.2282` edge `0.1345` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3883` n `49` status `ready` deltaP `30.3789` edge `0.0146` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
