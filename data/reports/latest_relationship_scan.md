# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T08:37:43.828984+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8099`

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

- `news_risk_high->unknown_4h` score `867.4434` n `42` status `ready` deltaP `10.54` edge `72.2239` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `23.8677` n `42` status `ready` deltaP `6.9718` edge `1.9596` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.2748` n `42` status `ready` deltaP `20.3034` edge `0.0055` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.2322` n `35` status `ready` deltaP `27.9315` edge `-0.002` maxDD `-0.4321`
- `news_risk_high->commodity_4h` score `0.592` n `42` status `ready` deltaP `17.6756` edge `-0.0088` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `0.3778` n `42` status `ready` deltaP `8.914` edge `0.0104` maxDD `-0.0677`
- `news_risk_high->metal_1h` score `0.3236` n `42` status `ready` deltaP `9.6735` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `-0.2375` n `91` status `ready` deltaP `2.6486` edge `0.0085` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.4662` n `42` status `ready` deltaP `-4.4625` edge `0.0003` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.5351` n `79` status `ready` deltaP `1.7926` edge `0.0204` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5791` n `91` status `ready` deltaP `-0.2501` edge `-0.0039` maxDD `-0.415`
- `news_risk_high->crypto_major_4h` score `-0.758` n `42` status `ready` deltaP `9.9231` edge `-0.0698` maxDD `-4.8159`
- `market_context_high->crypto_alt_1h` score `-1.0079` n `91` status `ready` deltaP `2.4479` edge `-0.0432` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.0728` n `91` status `ready` deltaP `-1.4987` edge `-0.0041` maxDD `-0.6911`
- `news_risk_high->commodity_1h` score `-1.1343` n `42` status `ready` deltaP `-13.1024` edge `-0.0053` maxDD `-0.222`
- `market_context_high->index_4h` score `-1.2163` n `79` status `ready` deltaP `-7.8303` edge `-0.0018` maxDD `-0.4881`
- `market_context_high->index_1h` score `-1.3064` n `91` status `ready` deltaP `-7.8404` edge `-0.0061` maxDD `-0.3732`
- `news_risk_high->index_4h` score `-1.5505` n `42` status `ready` deltaP `-21.1817` edge `-0.0168` maxDD `-0.262`
- `news_risk_high->fx_24h` score `-1.7668` n `35` status `ready` deltaP `-13.1895` edge `-0.0301` maxDD `-1.3458`
- `market_context_high->fx_4h` score `-1.8173` n `79` status `ready` deltaP `-2.8732` edge `-0.005` maxDD `-0.516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
