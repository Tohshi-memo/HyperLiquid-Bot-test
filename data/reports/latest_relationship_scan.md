# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T16:07:38.441595+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3986`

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

- `market_context_high->unknown_4h` score `739.9829` n `58` status `ready` deltaP `2.0869` edge `61.658` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `60.9384` n `58` status `ready` deltaP `64.4097` edge `4.6488` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `52.2642` n `58` status `ready` deltaP `62.1528` edge `3.941` maxDD `0.0`
- `market_context_high->equity_24h` score `25.0084` n `58` status `ready` deltaP `33.6806` edge `1.8595` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.4196` n `58` status `ready` deltaP `50.2786` edge `1.6751` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.511` n `58` status `ready` deltaP `44.0286` edge `1.3101` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.7703` n `58` status `ready` deltaP `41.1159` edge `0.5491` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.4218` n `58` status `ready` deltaP `34.672` edge `0.4152` maxDD `-1.229`
- `market_context_high->index_24h` score `5.3821` n `58` status `ready` deltaP `34.2014` edge `0.2205` maxDD `0.0`
- `market_context_high->index_4h` score `1.9766` n `58` status `ready` deltaP `20.7737` edge `0.0539` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8801` n `58` status `ready` deltaP `9.8854` edge `0.2995` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5716` n `58` status `ready` deltaP `8.5381` edge `0.2443` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.1772` n `58` status `ready` deltaP `12.4422` edge `0.0914` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3227` n `58` status `ready` deltaP `10.2622` edge `0.0013` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0761` n `58` status `ready` deltaP `5.0279` edge `0.0052` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1941` n `58` status `ready` deltaP `4.269` edge `0.0028` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.4064` n `58` status `ready` deltaP `3.2315` edge `0.0285` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.4191` n `58` status `ready` deltaP `6.5549` edge `-0.0081` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.6128` n `58` status `ready` deltaP `12.1408` edge `0.0202` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7112` n `58` status `ready` deltaP `-14.918` edge `-0.0434` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
