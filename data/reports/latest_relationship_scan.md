# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T05:37:26.762802+00:00`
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

- `risk_on_high->unknown_24h` score `400.393` n `54` status `ready` deltaP `0.8681` edge `33.3603` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `400.393` n `54` status `ready` deltaP `0.8681` edge `33.3603` maxDD `0.0`
- `news_risk_high->unknown_24h` score `394.7758` n `82` status `ready` deltaP `0.8681` edge `32.8922` maxDD `0.0`
- `market_context_high->unknown_24h` score `317.3242` n `226` status `ready` deltaP `0.8681` edge `26.4379` maxDD `0.0`
- `risk_on_high->unknown_4h` score `126.2794` n `54` status `ready` deltaP `6.4024` edge `10.4806` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `126.2794` n `54` status `ready` deltaP `6.4024` edge `10.4806` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.5048` n `236` status `ready` deltaP `2.1651` edge `4.5449` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.6969` n `83` status `ready` deltaP `-6.1034` edge `2.9597` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `5.5378` n `82` status `ready` deltaP `41.8022` edge `0.2239` maxDD `-0.2877`
- `risk_on_high->fx_24h` score `5.3965` n `54` status `ready` deltaP `54.6875` edge `0.0984` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.3965` n `54` status `ready` deltaP `54.6875` edge `0.0984` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `2.0364` n `82` status `ready` deltaP `29.154` edge `0.295` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.7578` n `82` status `ready` deltaP `13.5501` edge `0.3651` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.2886` n `54` status `ready` deltaP `19.6928` edge `0.0122` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2886` n `54` status `ready` deltaP `19.6928` edge `0.0122` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8227` n `83` status `ready` deltaP `16.4671` edge `0.003` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5665` n `83` status `ready` deltaP `13.1141` edge `0.0088` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2766` n `83` status `ready` deltaP `9.3211` edge `0.0009` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2363` n `83` status `ready` deltaP `13.9141` edge `0.0005` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0152` n `54` status `ready` deltaP `6.3983` edge `0.0028` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
