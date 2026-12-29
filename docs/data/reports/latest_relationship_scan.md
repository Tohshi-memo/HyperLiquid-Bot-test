# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T19:37:36.452134+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12611`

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

- `news_risk_high->unknown_24h` score `384.5924` n `74` status `ready` deltaP `0.8651` edge `32.0436` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.1836` n `227` status `ready` deltaP `0.8651` edge `27.6762` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.5976` n `58` status `ready` deltaP `0.8651` edge `24.4607` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.5976` n `58` status `ready` deltaP `0.8651` edge `24.4607` maxDD `0.0`
- `market_context_high->unknown_4h` score `117.5832` n `241` status `ready` deltaP `3.8451` edge `9.7819` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.62` n `58` status `ready` deltaP `7.1646` edge `8.0039` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.62` n `58` status `ready` deltaP `7.1646` edge `8.0039` maxDD `0.0`
- `news_risk_high->unknown_1h` score `17.0455` n `74` status `ready` deltaP `-7.2503` edge `1.4964` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2343` n `58` status `ready` deltaP `35.6819` edge `0.0528` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2343` n `58` status `ready` deltaP `35.6819` edge `0.0528` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7599` n `74` status `ready` deltaP `25.1426` edge `0.2863` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9656` n `74` status `ready` deltaP `19.8747` edge `0.0059` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7767` n `74` status `ready` deltaP `13.206` edge `0.0025` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.7031` n `74` status `ready` deltaP `15.1368` edge `0.0009` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.3629` n `74` status `ready` deltaP `19.3257` edge `-0.0575` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.3527` n `58` status `ready` deltaP `14.0033` edge `0.0053` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3527` n `58` status `ready` deltaP `14.0033` edge `0.0053` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1267` n `74` status `ready` deltaP `6.1701` edge `-0.0013` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0471` n `58` status `ready` deltaP `5.8435` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0471` n `58` status `ready` deltaP `5.8435` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
