# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T22:22:32.006096+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11882`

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

- `risk_on_high->unknown_24h` score `669.5816` n `45` status `ready` deltaP `0.8651` edge `55.7927` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `669.5816` n `45` status `ready` deltaP `0.8651` edge `55.7927` maxDD `0.0`
- `market_context_high->unknown_24h` score `591.3776` n `165` status `ready` deltaP `0.8651` edge `49.2757` maxDD `0.0`
- `news_risk_high->unknown_24h` score `496.3436` n `74` status `ready` deltaP `0.8651` edge `41.3562` maxDD `0.0`
- `market_context_high->unknown_4h` score `130.7846` n `233` status `ready` deltaP `5.2423` edge `10.8727` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.3185` n `58` status `ready` deltaP `8.6758` edge `7.9687` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.3185` n `58` status `ready` deltaP `8.6758` edge `7.9687` maxDD `0.0`
- `news_risk_high->unknown_1h` score `5.2949` n `74` status `ready` deltaP `-5.903` edge `0.5082` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2757` n `45` status `ready` deltaP `36.4398` edge `0.0512` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2757` n `45` status `ready` deltaP `36.4398` edge `0.0512` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.1092` n `74` status `ready` deltaP `18.9142` edge `0.2444` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.9732` n `74` status `ready` deltaP `18.1229` edge `0.0035` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8646` n `74` status `ready` deltaP `22.2669` edge `-0.0353` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5299` n `74` status `ready` deltaP `10.3617` edge `0.0009` maxDD `-0.0655`
- `market_context_high->fx_24h` score `0.5198` n `165` status `ready` deltaP `18.056` edge `0.0277` maxDD `-1.0474`
- `news_risk_high->fx_4h` score `0.4779` n `74` status `ready` deltaP `14.618` edge `0.0003` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1126` n `74` status `ready` deltaP `5.8707` edge `-0.0011` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0357` n `58` status `ready` deltaP `8.7466` edge `-0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0357` n `58` status `ready` deltaP `8.7466` edge `-0.0003` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
