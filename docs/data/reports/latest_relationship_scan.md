# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T14:37:42.949711+00:00`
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

- `news_risk_high->unknown_24h` score `401.6228` n `74` status `ready` deltaP `0.8651` edge `33.4628` maxDD `0.0`
- `market_context_high->unknown_24h` score `327.434` n `229` status `ready` deltaP `0.8651` edge `27.2804` maxDD `0.0`
- `risk_on_high->unknown_24h` score `310.628` n `58` status `ready` deltaP `0.8651` edge `25.8799` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `310.628` n `58` status `ready` deltaP `0.8651` edge `25.8799` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.1857` n `233` status `ready` deltaP `4.036` edge `10.7475` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `94.7196` n `58` status `ready` deltaP `7.4695` edge `7.8435` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `94.7196` n `58` status `ready` deltaP `7.4695` edge `7.8435` maxDD `0.0`
- `news_risk_high->unknown_1h` score `16.7263` n `74` status `ready` deltaP `-7.1006` edge `1.4688` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2091` n `58` status `ready` deltaP `35.6819` edge `0.0507` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2091` n `58` status `ready` deltaP `35.6819` edge `0.0507` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0054` n `74` status `ready` deltaP `26.0076` edge `0.312` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8136` n `74` status `ready` deltaP `18.3503` edge `0.0034` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.4152` n `74` status `ready` deltaP `13.3075` edge `-0.0109` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.2539` n `58` status `ready` deltaP `12.4789` edge `0.0028` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2539` n `58` status `ready` deltaP `12.4789` edge `0.0028` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1699` n `74` status `ready` deltaP `17.7686` edge `-0.0632` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `0.02` n `74` status `ready` deltaP `4.6731` edge `-0.005` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
