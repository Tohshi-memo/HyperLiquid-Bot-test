# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T14:37:22.984881+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3921`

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

- `market_context_high->unknown_4h` score `751.1525` n `58` status `ready` deltaP `2.0869` edge `62.5888` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `59.0058` n `58` status `ready` deltaP `63.3681` edge `4.4947` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `50.6338` n `58` status `ready` deltaP `61.6319` edge `3.8086` maxDD `0.0`
- `market_context_high->equity_24h` score `24.5471` n `58` status `ready` deltaP `32.6389` edge `1.828` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.1232` n `58` status `ready` deltaP `50.2786` edge `1.6504` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.2998` n `58` status `ready` deltaP `44.0286` edge `1.2925` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.6702` n `58` status `ready` deltaP `40.0742` edge `0.5477` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.3104` n `58` status `ready` deltaP `33.9098` edge `0.411` maxDD `-1.229`
- `market_context_high->index_24h` score `5.2544` n `58` status `ready` deltaP `33.1597` edge `0.2168` maxDD `0.0`
- `market_context_high->index_4h` score `1.912` n `58` status `ready` deltaP `20.0115` edge `0.0536` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.7842` n `58` status `ready` deltaP `9.4363` edge `0.2902` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.531` n `58` status `ready` deltaP `8.5381` edge `0.2391` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.1042` n `58` status `ready` deltaP `11.68` edge `0.0904` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3391` n `58` status `ready` deltaP `10.5616` edge `0.0014` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0905` n `58` status `ready` deltaP `4.8782` edge `0.005` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1692` n `58` status `ready` deltaP `4.7181` edge `0.003` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.3814` n `58` status `ready` deltaP `7.0122` edge `-0.008` maxDD `-1.3089`
- `market_context_high->equity_1h` score `-0.4352` n `58` status `ready` deltaP `3.0818` edge `0.0271` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6701` n `58` status `ready` deltaP `11.0991` edge `0.0198` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7365` n `58` status `ready` deltaP `-15.3753` edge `-0.0436` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
