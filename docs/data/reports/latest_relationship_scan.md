# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T15:22:32.414290+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3929`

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

- `market_context_high->unknown_4h` score `749.8229` n `58` status `ready` deltaP `2.0869` edge `62.478` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `59.9427` n `58` status `ready` deltaP `63.8889` edge `4.5693` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `51.4042` n `58` status `ready` deltaP `61.6319` edge `3.8728` maxDD `0.0`
- `market_context_high->equity_24h` score `24.764` n `58` status `ready` deltaP `33.1597` edge `1.8426` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.2444` n `58` status `ready` deltaP `50.2786` edge `1.6605` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.3826` n `58` status `ready` deltaP `44.0286` edge `1.2994` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.7226` n `58` status `ready` deltaP `40.595` edge `0.5486` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.3456` n `58` status `ready` deltaP `34.2147` edge `0.4119` maxDD `-1.229`
- `market_context_high->index_24h` score `5.3164` n `58` status `ready` deltaP `33.6806` edge `0.2185` maxDD `0.0`
- `market_context_high->index_4h` score `1.9364` n `58` status `ready` deltaP `20.3164` edge `0.0536` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8045` n `58` status `ready` deltaP `9.586` edge `0.2918` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5201` n `58` status `ready` deltaP `8.3884` edge `0.2387` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.1334` n `58` status `ready` deltaP `11.9849` edge `0.0908` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3391` n `58` status `ready` deltaP `10.5616` edge `0.0014` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0905` n `58` status `ready` deltaP `4.8782` edge `0.005` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1941` n `58` status `ready` deltaP `4.269` edge `0.0028` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.3814` n `58` status `ready` deltaP `7.0122` edge `-0.008` maxDD `-1.3089`
- `market_context_high->equity_1h` score `-0.4424` n `58` status `ready` deltaP `3.0818` edge `0.0265` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6414` n `58` status `ready` deltaP `11.6199` edge `0.02` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7365` n `58` status `ready` deltaP `-15.3753` edge `-0.0436` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
