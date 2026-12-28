# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T22:07:34.403812+00:00`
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

- `risk_on_high->unknown_24h` score `702.6692` n `44` status `ready` deltaP `0.8651` edge `58.55` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `702.6692` n `44` status `ready` deltaP `0.8651` edge `58.55` maxDD `0.0`
- `market_context_high->unknown_24h` score `599.8976` n `164` status `ready` deltaP `0.8651` edge `49.9857` maxDD `0.0`
- `news_risk_high->unknown_24h` score `496.5068` n `74` status `ready` deltaP `0.8651` edge `41.3698` maxDD `0.0`
- `market_context_high->unknown_4h` score `126.1034` n `233` status `ready` deltaP `5.2423` edge `10.4826` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `91.6373` n `58` status `ready` deltaP `8.6758` edge `7.5786` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `91.6373` n `58` status `ready` deltaP `8.6758` edge `7.5786` maxDD `0.0`
- `risk_on_high->fx_24h` score `3.256` n `44` status `ready` deltaP `36.2378` edge `0.0509` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.256` n `44` status `ready` deltaP `36.2378` edge `0.0509` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.0792` n `74` status `ready` deltaP `18.7412` edge `0.2417` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.9878` n `74` status `ready` deltaP `18.2751` edge `0.0037` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8598` n `74` status `ready` deltaP `22.2669` edge `-0.0357` maxDD `-0.2877`
- `news_risk_high->unknown_1h` score `0.8393` n `74` status `ready` deltaP `-5.903` edge `0.1369` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `0.5299` n `74` status `ready` deltaP `10.3617` edge `0.0009` maxDD `-0.0655`
- `market_context_high->fx_24h` score `0.5041` n `164` status `ready` deltaP `17.8897` edge `0.0275` maxDD `-1.0474`
- `news_risk_high->fx_4h` score `0.4912` n `74` status `ready` deltaP `14.7702` edge `0.0004` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1049` n `74` status `ready` deltaP `5.721` edge `-0.0011` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
