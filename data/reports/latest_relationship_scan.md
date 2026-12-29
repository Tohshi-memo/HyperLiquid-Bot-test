# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T19:52:41.307140+00:00`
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

- `news_risk_high->unknown_24h` score `384.656` n `74` status `ready` deltaP `0.8651` edge `32.0489` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.2472` n `227` status `ready` deltaP `0.8651` edge `27.6815` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.6612` n `58` status `ready` deltaP `0.8651` edge `24.466` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.6612` n `58` status `ready` deltaP `0.8651` edge `24.466` maxDD `0.0`
- `market_context_high->unknown_4h` score `116.5415` n `242` status `ready` deltaP `3.8588` edge `9.695` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.2468` n `58` status `ready` deltaP `7.1646` edge `7.9728` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.2468` n `58` status `ready` deltaP `7.1646` edge `7.9728` maxDD `0.0`
- `news_risk_high->unknown_1h` score `16.9147` n `74` status `ready` deltaP `-7.2503` edge `1.4855` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2367` n `58` status `ready` deltaP `35.6819` edge `0.053` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2367` n `58` status `ready` deltaP `35.6819` edge `0.053` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7537` n `74` status `ready` deltaP `25.1426` edge `0.2855` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9668` n `74` status `ready` deltaP `19.8747` edge `0.006` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7886` n `74` status `ready` deltaP `13.3557` edge `0.0025` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.7225` n `74` status `ready` deltaP `15.2892` edge `0.0015` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.3887` n `74` status `ready` deltaP `19.4987` edge `-0.0565` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.3535` n `58` status `ready` deltaP `14.0033` edge `0.0054` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3535` n `58` status `ready` deltaP `14.0033` edge `0.0054` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.136` n `74` status `ready` deltaP `6.3198` edge `-0.0011` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0394` n `58` status `ready` deltaP `5.9932` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0394` n `58` status `ready` deltaP `5.9932` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
