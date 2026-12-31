# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T03:51:45.571929+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12803`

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

- `risk_on_high->unknown_24h` score `419.9794` n `54` status `ready` deltaP `0.8681` edge `34.9925` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `419.9794` n `54` status `ready` deltaP `0.8681` edge `34.9925` maxDD `0.0`
- `news_risk_high->unknown_24h` score `395.563` n `75` status `ready` deltaP `0.8681` edge `32.9578` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.429` n `229` status `ready` deltaP `0.8681` edge `26.6133` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.1438` n `54` status `ready` deltaP `6.4024` edge `10.2193` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.1438` n `54` status `ready` deltaP `6.4024` edge `10.2193` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.3795` n `239` status `ready` deltaP `2.2183` edge `4.5341` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.8445` n `83` status `ready` deltaP `-5.9537` edge `2.971` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.2704` n `54` status `ready` deltaP `53.4722` edge `0.096` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.2704` n `54` status `ready` deltaP `53.4722` edge `0.096` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.4635` n `75` status `ready` deltaP `40.7778` edge `0.1412` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.2167` n `75` status `ready` deltaP `17.2291` edge `0.3994` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.7908` n `75` status `ready` deltaP `25.3611` edge `0.2888` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2058` n `54` status `ready` deltaP `18.7782` edge `0.0114` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2058` n `54` status `ready` deltaP `18.7782` edge `0.0114` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9751` n `83` status `ready` deltaP `16.4671` edge `0.0157` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5533` n `83` status `ready` deltaP `12.8147` edge `0.0091` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2758` n `83` status `ready` deltaP `9.3211` edge `0.0008` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1825` n `83` status `ready` deltaP `12.9995` edge `-0.0003` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0159` n `54` status `ready` deltaP `6.3983` edge `0.0027` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
