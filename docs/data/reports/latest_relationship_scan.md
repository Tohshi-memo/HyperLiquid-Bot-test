# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T01:37:31.687735+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12361`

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

- `risk_on_high->unknown_24h` score `420.0982` n `54` status `ready` deltaP `0.8681` edge `35.0024` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.0982` n `54` status `ready` deltaP `0.8681` edge `35.0024` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.1906` n `74` status `ready` deltaP `0.8681` edge `34.5101` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.5478` n `229` status `ready` deltaP `0.8681` edge `26.6232` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.6484` n `54` status `ready` deltaP `6.8598` edge `10.2583` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.6484` n `54` status `ready` deltaP `6.8598` edge `10.2583` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.8841` n `239` status `ready` deltaP `2.6757` edge `4.5731` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.8972` n `83` status `ready` deltaP `-5.804` edge `2.9744` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.0974` n `54` status `ready` deltaP `51.9097` edge `0.092` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.0974` n `54` status `ready` deltaP `51.9097` edge `0.092` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.2653` n `74` status `ready` deltaP `39.9211` edge `0.1304` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.0595` n `74` status `ready` deltaP `16.4414` edge `0.3845` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8274` n `74` status `ready` deltaP `25.0891` edge `0.2953` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1036` n `54` status `ready` deltaP `17.7111` edge `0.01` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1036` n `54` status `ready` deltaP `17.7111` edge `0.01` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.0399` n `83` status `ready` deltaP `16.4671` edge `0.0211` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6087` n `83` status `ready` deltaP `12.9644` edge `0.0152` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2252` n `83` status `ready` deltaP `8.4229` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1161` n `83` status `ready` deltaP `11.9324` edge `-0.0017` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0666` n `54` status `ready` deltaP `5.5001` edge `0.0022` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
