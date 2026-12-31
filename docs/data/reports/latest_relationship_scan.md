# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T06:37:24.814535+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12659`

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

- `news_risk_high->unknown_24h` score `393.6406` n `83` status `ready` deltaP `0.8681` edge `32.7976` maxDD `0.0`
- `risk_on_high->unknown_24h` score `393.1966` n `54` status `ready` deltaP `0.8681` edge `32.7606` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `393.1966` n `54` status `ready` deltaP `0.8681` edge `32.7606` maxDD `0.0`
- `market_context_high->unknown_24h` score `316.0726` n `225` status `ready` deltaP `0.8681` edge `26.3336` maxDD `0.0`
- `risk_on_high->unknown_4h` score `127.1014` n `54` status `ready` deltaP `6.4024` edge `10.5491` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `127.1014` n `54` status `ready` deltaP `6.4024` edge `10.5491` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.7774` n `235` status `ready` deltaP `2.1471` edge `4.7344` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.8121` n `83` status `ready` deltaP `-6.1034` edge `2.9693` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `5.5976` n `83` status `ready` deltaP `41.9344` edge `0.228` maxDD `-0.2877`
- `risk_on_high->fx_24h` score `5.47` n `54` status `ready` deltaP `55.3819` edge `0.0999` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.47` n `54` status `ready` deltaP `55.3819` edge `0.0999` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `2.0074` n `83` status `ready` deltaP `29.1061` edge `0.2916` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.7743` n `83` status `ready` deltaP `13.6128` edge `0.3668` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.291` n `54` status `ready` deltaP `19.6928` edge `0.0124` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.291` n `54` status `ready` deltaP `19.6928` edge `0.0124` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7531` n `83` status `ready` deltaP `16.4671` edge `-0.0028` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6078` n `83` status `ready` deltaP `13.7129` edge `0.0101` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2929` n `83` status `ready` deltaP `9.6205` edge `0.001` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2379` n `83` status `ready` deltaP `13.9141` edge `0.0007` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `0.0012` n `54` status `ready` deltaP `6.6977` edge `0.0029` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
