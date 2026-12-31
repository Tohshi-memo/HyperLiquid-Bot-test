# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T04:52:47.241075+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12737`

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

- `risk_on_high->unknown_24h` score `410.4094` n `54` status `ready` deltaP `0.8681` edge `34.195` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `410.4094` n `54` status `ready` deltaP `0.8681` edge `34.195` maxDD `0.0`
- `news_risk_high->unknown_24h` score `385.3774` n `79` status `ready` deltaP `0.8681` edge `32.109` maxDD `0.0`
- `market_context_high->unknown_24h` score `309.859` n `229` status `ready` deltaP `0.8681` edge `25.8158` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.1174` n `54` status `ready` deltaP `6.4024` edge `10.2171` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.1174` n `54` status `ready` deltaP `6.4024` edge `10.2171` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.3531` n `239` status `ready` deltaP `2.2183` edge `4.5319` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.7581` n `83` status `ready` deltaP `-5.9537` edge `2.9638` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.344` n `54` status `ready` deltaP `54.1666` edge `0.0975` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.344` n `54` status `ready` deltaP `54.1666` edge `0.0975` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.1757` n `79` status `ready` deltaP `41.3854` edge `0.1965` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.0129` n `79` status `ready` deltaP `15.0207` edge `0.388` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.945` n `79` status `ready` deltaP `27.6371` edge `0.2934` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2472` n `54` status `ready` deltaP `19.2355` edge `0.0118` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2472` n `54` status `ready` deltaP `19.2355` edge `0.0118` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8839` n `83` status `ready` deltaP `16.4671` edge `0.0081` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5455` n `83` status `ready` deltaP `12.8147` edge `0.0081` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2844` n `83` status `ready` deltaP `9.4708` edge `0.0009` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2094` n `83` status `ready` deltaP `13.4568` edge `0.0001` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0074` n `54` status `ready` deltaP `6.548` edge `0.0028` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
