# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T16:52:29.854086+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12580`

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

- `news_risk_high->unknown_24h` score `387.5816` n `74` status `ready` deltaP `0.8651` edge `32.2927` maxDD `0.0`
- `market_context_high->unknown_24h` score `312.1268` n `231` status `ready` deltaP `0.8651` edge `26.0048` maxDD `0.0`
- `risk_on_high->unknown_24h` score `296.5868` n `58` status `ready` deltaP `0.8651` edge `24.7098` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `296.5868` n `58` status `ready` deltaP `0.8651` edge `24.7098` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.0413` n `234` status `ready` deltaP `3.7458` edge `10.7374` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.7352` n `58` status `ready` deltaP `7.1646` edge `8.0135` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.7352` n `58` status `ready` deltaP `7.1646` edge `8.0135` maxDD `0.0`
- `news_risk_high->unknown_1h` score `16.3951` n `74` status `ready` deltaP `-7.1006` edge `1.4412` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2103` n `58` status `ready` deltaP `35.6819` edge `0.0508` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2103` n `58` status `ready` deltaP `35.6819` edge `0.0508` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.8496` n `74` status `ready` deltaP `25.1426` edge `0.2978` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8306` n `74` status `ready` deltaP `18.5028` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.688` n `74` status `ready` deltaP `12.1581` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.5167` n `74` status `ready` deltaP `13.9172` edge `-0.0065` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.265` n `58` status `ready` deltaP `12.6314` edge `0.0032` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.265` n `58` status `ready` deltaP `12.6314` edge `0.0032` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1615` n `74` status `ready` deltaP `17.7686` edge `-0.0639` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `0.0893` n `74` status `ready` deltaP `5.5713` edge `-0.0021` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1047` n `58` status `ready` deltaP `4.7956` edge `0.002` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1047` n `58` status `ready` deltaP `4.7956` edge `0.002` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
