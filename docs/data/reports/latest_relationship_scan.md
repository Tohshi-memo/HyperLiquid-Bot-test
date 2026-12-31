# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T04:22:40.525024+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12777`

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

- `risk_on_high->unknown_24h` score `416.8402` n `54` status `ready` deltaP `0.8681` edge `34.7309` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `416.8402` n `54` status `ready` deltaP `0.8681` edge `34.7309` maxDD `0.0`
- `news_risk_high->unknown_24h` score `379.8958` n `77` status `ready` deltaP `0.8681` edge `31.6522` maxDD `0.0`
- `market_context_high->unknown_24h` score `316.2898` n `229` status `ready` deltaP `0.8681` edge `26.3517` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.085` n `54` status `ready` deltaP `6.4024` edge `10.2144` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.085` n `54` status `ready` deltaP `6.4024` edge `10.2144` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.3207` n `239` status `ready` deltaP `2.2183` edge `4.5292` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.7881` n `83` status `ready` deltaP `-5.9537` edge `2.9663` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.3078` n `54` status `ready` deltaP `53.8194` edge `0.0968` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.3078` n `54` status `ready` deltaP `53.8194` edge `0.0968` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.8232` n `77` status `ready` deltaP `41.0895` edge `0.1691` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.1121` n `77` status `ready` deltaP `16.0873` edge `0.3936` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8692` n `77` status `ready` deltaP `26.5377` edge `0.291` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2326` n `54` status `ready` deltaP `19.0831` edge `0.0116` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2326` n `54` status `ready` deltaP `19.0831` edge `0.0116` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9307` n `83` status `ready` deltaP `16.4671` edge `0.012` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5486` n `83` status `ready` deltaP `12.8147` edge `0.0085` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2929` n `83` status `ready` deltaP `9.6205` edge `0.001` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1999` n `83` status `ready` deltaP `13.3044` edge `-0.0001` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `0.0012` n `54` status `ready` deltaP `6.6977` edge `0.0029` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
