# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T15:07:38.651821+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10657`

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

- `market_context_high->unknown_24h` score `864.9155` n `31` status `ready` deltaP `3.2986` edge `72.0543` maxDD `0.0`
- `news_risk_high->unknown_24h` score `187.6259` n `49` status `ready` deltaP `3.2986` edge `15.6135` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.7218` n `49` status `ready` deltaP `44.9193` edge `6.539` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.7041` n `49` status `ready` deltaP `38.5417` edge `5.4684` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.0026` n `31` status `ready` deltaP `35.3159` edge `2.2718` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.2656` n `31` status `ready` deltaP `45.6597` edge `2.1344` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0147` n `31` status `ready` deltaP `52.1341` edge `1.487` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.7377` n `31` status `ready` deltaP `15.5578` edge `1.7044` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.0269` n `49` status `ready` deltaP `39.5373` edge `1.0892` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8494` n `49` status `ready` deltaP `31.7259` edge `0.9961` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.4077` n `49` status `ready` deltaP `28.2198` edge `0.7588` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.8404` n `31` status `ready` deltaP `29.2732` edge `0.6756` maxDD `-2.0577`
- `market_context_high->unknown_4h` score `8.3361` n `31` status `ready` deltaP `2.262` edge `0.6901` maxDD `-0.5073`
- `news_risk_high->commodity_24h` score `6.8217` n `49` status `ready` deltaP `39.6152` edge `0.3533` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2135` n `49` status `ready` deltaP `44.4409` edge `0.1524` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0145` n `49` status `ready` deltaP `47.612` edge `0.1047` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8394` n `31` status `ready` deltaP `16.1628` edge `0.3242` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.145` n `49` status `ready` deltaP `44.8606` edge `0.0653` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2294` n `31` status `ready` deltaP `26.7977` edge `0.1292` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4175` n `49` status `ready` deltaP `30.6838` edge `0.015` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
