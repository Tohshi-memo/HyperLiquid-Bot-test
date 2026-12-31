# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T05:22:29.983991+00:00`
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

- `risk_on_high->unknown_24h` score `403.7398` n `54` status `ready` deltaP `0.8681` edge `33.6392` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `403.7398` n `54` status `ready` deltaP `0.8681` edge `33.6392` maxDD `0.0`
- `news_risk_high->unknown_24h` score `391.8238` n `81` status `ready` deltaP `0.8681` edge `32.6462` maxDD `0.0`
- `market_context_high->unknown_24h` score `314.7682` n `227` status `ready` deltaP `0.8681` edge `26.2249` maxDD `0.0`
- `risk_on_high->unknown_4h` score `126.1366` n `54` status `ready` deltaP `6.4024` edge `10.4687` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `126.1366` n `54` status `ready` deltaP `6.4024` edge `10.4687` maxDD `0.0`
- `market_context_high->unknown_4h` score `52.8155` n `237` status `ready` deltaP `2.183` edge `4.404` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.6801` n `83` status `ready` deltaP `-6.1034` edge `2.9583` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `5.437` n `81` status `ready` deltaP `41.6667` edge `0.2164` maxDD `-0.2877`
- `risk_on_high->fx_24h` score `5.379` n `54` status `ready` deltaP `54.5138` edge `0.0981` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.379` n `54` status `ready` deltaP `54.5138` edge `0.0981` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `2.0032` n `81` status `ready` deltaP `28.6651` edge `0.294` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.8425` n `81` status `ready` deltaP `14.0239` edge `0.3728` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.274` n `54` status `ready` deltaP `19.5404` edge `0.012` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.274` n `54` status `ready` deltaP `19.5404` edge `0.012` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8407` n `83` status `ready` deltaP `16.4671` edge `0.0045` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5556` n `83` status `ready` deltaP `12.9644` edge `0.0084` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2766` n `83` status `ready` deltaP `9.3211` edge `0.0009` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2268` n `83` status `ready` deltaP `13.7617` edge `0.0003` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0152` n `54` status `ready` deltaP `6.3983` edge `0.0028` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
