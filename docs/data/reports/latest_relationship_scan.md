# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T06:07:39.450983+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12685`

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

- `news_risk_high->unknown_24h` score `394.1794` n `83` status `ready` deltaP `0.8681` edge `32.8425` maxDD `0.0`
- `risk_on_high->unknown_24h` score `393.7354` n `54` status `ready` deltaP `0.8681` edge `32.8055` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `393.7354` n `54` status `ready` deltaP `0.8681` edge `32.8055` maxDD `0.0`
- `market_context_high->unknown_24h` score `316.6114` n `225` status `ready` deltaP `0.8681` edge `26.3785` maxDD `0.0`
- `risk_on_high->unknown_4h` score `126.6298` n `54` status `ready` deltaP `6.4024` edge `10.5098` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `126.6298` n `54` status `ready` deltaP `6.4024` edge `10.5098` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.3058` n `235` status `ready` deltaP `2.1471` edge `4.6951` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.7281` n `83` status `ready` deltaP `-6.1034` edge `2.9623` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `5.6276` n `83` status `ready` deltaP `41.9344` edge `0.2305` maxDD `-0.2877`
- `risk_on_high->fx_24h` score `5.4338` n `54` status `ready` deltaP `55.0347` edge `0.0992` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.4338` n `54` status `ready` deltaP `55.0347` edge `0.0992` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `2.0496` n `83` status `ready` deltaP `29.4533` edge `0.2947` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.7118` n `83` status `ready` deltaP `13.2655` edge `0.3611` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.291` n `54` status `ready` deltaP `19.6928` edge `0.0124` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.291` n `54` status `ready` deltaP `19.6928` edge `0.0124` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7867` n `83` status `ready` deltaP `16.4671` edge `0.0` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5876` n `83` status `ready` deltaP `13.4135` edge `0.0095` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2766` n `83` status `ready` deltaP `9.3211` edge `0.0009` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2379` n `83` status `ready` deltaP `13.9141` edge `0.0007` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0152` n `54` status `ready` deltaP `6.3983` edge `0.0028` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
