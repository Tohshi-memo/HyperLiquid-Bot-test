# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T14:07:39.886833+00:00`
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

- `market_context_high->unknown_4h` score `755.9801` n `58` status `ready` deltaP `2.0869` edge `62.9911` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `58.4045` n `58` status `ready` deltaP `63.0208` edge `4.4469` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `50.149` n `58` status `ready` deltaP `61.6319` edge `3.7682` maxDD `0.0`
- `market_context_high->equity_24h` score `24.3825` n `58` status `ready` deltaP `32.2917` edge `1.8166` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.0308` n `58` status `ready` deltaP `50.2786` edge `1.6427` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.2578` n `58` status `ready` deltaP `44.0286` edge `1.289` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.634` n `58` status `ready` deltaP `39.727` edge `0.547` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.2788` n `58` status `ready` deltaP `33.6049` edge `0.4104` maxDD `-1.229`
- `market_context_high->index_24h` score `5.211` n `58` status `ready` deltaP `32.8125` edge `0.2155` maxDD `0.0`
- `market_context_high->index_4h` score `1.9242` n `58` status `ready` deltaP `20.164` edge `0.0536` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8606` n `58` status `ready` deltaP `9.586` edge `0.299` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.6113` n `58` status `ready` deltaP `8.8375` edge `0.2474` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.1054` n `58` status `ready` deltaP `11.68` edge `0.0905` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3235` n `58` status `ready` deltaP `10.2622` edge `0.0014` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0749` n `58` status `ready` deltaP `5.0279` edge `0.0053` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1606` n `58` status `ready` deltaP `4.8678` edge `0.0031` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.3884` n `58` status `ready` deltaP `3.2315` edge `0.03` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.3936` n `58` status `ready` deltaP `6.8598` edge `-0.008` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.6889` n `58` status `ready` deltaP `10.7519` edge `0.0197` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7373` n `58` status `ready` deltaP `-15.3753` edge `-0.0437` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
