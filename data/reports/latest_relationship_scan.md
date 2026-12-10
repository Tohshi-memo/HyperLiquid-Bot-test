# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T14:07:27.965801+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10639`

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

- `market_context_high->unknown_24h` score `854.3975` n `31` status `ready` deltaP `3.2986` edge `71.1778` maxDD `0.0`
- `news_risk_high->unknown_24h` score `177.1079` n `49` status `ready` deltaP `3.2986` edge `14.737` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.6342` n `49` status `ready` deltaP `44.9193` edge `6.5317` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8699` n `49` status `ready` deltaP `38.8889` edge `5.4799` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1683` n `31` status `ready` deltaP `35.6631` edge `2.2833` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.4356` n `31` status `ready` deltaP `46.1806` edge `2.1451` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0991` n `31` status `ready` deltaP `52.439` edge `1.492` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6501` n `31` status `ready` deltaP `15.5578` edge `1.6971` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.197` n `49` status `ready` deltaP `40.0582` edge `1.0999` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9338` n `49` status `ready` deltaP `32.0308` edge `1.0011` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `13.154` n `49` status `ready` deltaP `1.8666` edge `1.0991` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.5619` n `49` status `ready` deltaP `28.6772` edge `0.7686` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9946` n `31` status `ready` deltaP `29.7306` edge `0.6854` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.9198` n `49` status `ready` deltaP `40.1361` edge `0.358` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2557` n `49` status `ready` deltaP `44.7881` edge `0.1536` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0085` n `49` status `ready` deltaP `47.612` edge `0.1042` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.7062` n `31` status `ready` deltaP `15.8634` edge `0.3151` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1678` n `49` status `ready` deltaP `44.8606` edge `0.0672` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2716` n `31` status `ready` deltaP `27.1449` edge `0.1304` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3615` n `49` status `ready` deltaP `30.0741` edge `0.0144` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
