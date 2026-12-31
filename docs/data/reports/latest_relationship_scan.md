# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T12:37:33.012631+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12525`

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

- `news_risk_high->unknown_24h` score `412.5962` n `83` status `ready` deltaP `0.3472` edge `34.3807` maxDD `0.0`
- `risk_on_high->unknown_24h` score `411.8726` n `54` status `ready` deltaP `0.3472` edge `34.3204` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `411.8726` n `54` status `ready` deltaP `0.3472` edge `34.3204` maxDD `0.0`
- `market_context_high->unknown_24h` score `334.841` n `225` status `ready` deltaP `0.3472` edge `27.9011` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.2678` n `54` status `ready` deltaP `6.4024` edge `14.1463` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.2678` n `54` status `ready` deltaP `6.4024` edge `14.1463` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.4178` n `235` status `ready` deltaP `2.1471` edge `8.3711` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.7338` n `83` status `ready` deltaP `-6.7022` edge `4.5501` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.0729` n `54` status `ready` deltaP `-5.9436` edge `1.5727` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.0729` n `54` status `ready` deltaP `-5.9436` edge `1.5727` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.1457` n `235` status `ready` deltaP `1.9366` edge `0.9429` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.8598` n `54` status `ready` deltaP `59.5486` edge `0.1046` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.8598` n `54` status `ready` deltaP `59.5486` edge `0.1046` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.7892` n `83` status `ready` deltaP `38.1149` edge `0.1861` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.4592` n `83` status `ready` deltaP `24.9394` edge `0.2491` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.3878` n `83` status `ready` deltaP `17.3694` edge `0.2922` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.2838` n `54` status `ready` deltaP `19.6928` edge `0.0118` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2838` n `54` status `ready` deltaP `19.6928` edge `0.0118` maxDD `-0.2218`
- `news_risk_high->unknown_4h` score `1.2191` n `83` status `ready` deltaP `3.9928` edge `0.0914` maxDD `-0.6475`
- `news_risk_high->metal_4h` score `0.7809` n `83` status `ready` deltaP `16.6195` edge `-0.0015` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
