# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T11:22:27.493689+00:00`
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

- `market_context_high->unknown_24h` score `832.9499` n `31` status `ready` deltaP `3.2986` edge `69.3905` maxDD `0.0`
- `news_risk_high->unknown_24h` score `155.6603` n `49` status `ready` deltaP `3.2986` edge `12.9497` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0145` n `49` status `ready` deltaP `43.8776` edge `6.487` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.9025` n `49` status `ready` deltaP `39.2361` edge `5.4803` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.2009` n `31` status `ready` deltaP `36.0103` edge `2.2837` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.8186` n `31` status `ready` deltaP `46.5278` edge `2.1747` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.2019` n `31` status `ready` deltaP `51.8293` edge `1.4213` maxDD `0.0`
- `news_risk_high->unknown_1h` score `18.0381` n `49` status `ready` deltaP `1.5672` edge `1.5081` maxDD `-0.5632`
- `market_context_high->crypto_major_24h` score `18.0304` n `31` status `ready` deltaP `14.5161` edge `1.6524` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.5799` n `49` status `ready` deltaP `40.4054` edge `1.1295` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.0366` n `49` status `ready` deltaP `31.4211` edge `0.9304` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.7905` n `49` status `ready` deltaP `27.915` edge `0.7094` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.2232` n `31` status `ready` deltaP `28.9684` edge `0.6262` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1814` n `49` status `ready` deltaP `41.3513` edge `0.3717` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4317` n `49` status `ready` deltaP `46.5242` edge `0.1567` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.2634` n `49` status `ready` deltaP `48.6536` edge `0.1185` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.6066` n `31` status `ready` deltaP `16.0131` edge `0.3058` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2572` n `49` status `ready` deltaP `45.318` edge `0.0716` maxDD `-0.183`
- `market_context_high->index_24h` score `3.4477` n `31` status `ready` deltaP `28.881` edge `0.1335` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3615` n `49` status `ready` deltaP `30.0741` edge `0.0144` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
