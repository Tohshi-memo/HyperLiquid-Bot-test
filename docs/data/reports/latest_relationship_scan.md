# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T14:07:44.964715+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12475`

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

- `news_risk_high->unknown_24h` score `406.904` n `74` status `ready` deltaP `0.8651` edge `33.9029` maxDD `0.0`
- `market_context_high->unknown_24h` score `330.7556` n `227` status `ready` deltaP `0.8651` edge `27.5572` maxDD `0.0`
- `risk_on_high->unknown_24h` score `315.9092` n `58` status `ready` deltaP `0.8651` edge `26.32` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `315.9092` n `58` status `ready` deltaP `0.8651` edge `26.32` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.2965` n `233` status `ready` deltaP `4.3409` edge `10.7547` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `94.8304` n `58` status `ready` deltaP `7.7744` edge `7.8507` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `94.8304` n `58` status `ready` deltaP `7.7744` edge `7.8507` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.6927` n `74` status `ready` deltaP `-7.1006` edge `1.216` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2091` n `58` status `ready` deltaP `35.6819` edge `0.0507` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2091` n `58` status `ready` deltaP `35.6819` edge `0.0507` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0218` n `74` status `ready` deltaP `26.0076` edge `0.3141` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8392` n `74` status `ready` deltaP `18.6552` edge `0.0035` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6856` n `74` status `ready` deltaP `12.1581` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.3752` n `74` status `ready` deltaP `13.0026` edge `-0.0122` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.2706` n `58` status `ready` deltaP `12.7838` edge `0.0029` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2706` n `58` status `ready` deltaP `12.7838` edge `0.0029` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1651` n `74` status `ready` deltaP `17.7686` edge `-0.0636` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `0.002` n `74` status `ready` deltaP `4.3737` edge `-0.0053` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1063` n `58` status `ready` deltaP `4.7956` edge `0.0018` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1063` n `58` status `ready` deltaP `4.7956` edge `0.0018` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
