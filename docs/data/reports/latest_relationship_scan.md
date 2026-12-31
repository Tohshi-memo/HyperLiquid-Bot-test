# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T06:52:56.022351+00:00`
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

- `news_risk_high->unknown_24h` score `393.4198` n `83` status `ready` deltaP `0.8681` edge `32.7792` maxDD `0.0`
- `risk_on_high->unknown_24h` score `392.9758` n `54` status `ready` deltaP `0.8681` edge `32.7422` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `392.9758` n `54` status `ready` deltaP `0.8681` edge `32.7422` maxDD `0.0`
- `market_context_high->unknown_24h` score `315.8518` n `225` status `ready` deltaP `0.8681` edge `26.3152` maxDD `0.0`
- `risk_on_high->unknown_4h` score `127.2946` n `54` status `ready` deltaP `6.4024` edge `10.5652` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `127.2946` n `54` status `ready` deltaP `6.4024` edge `10.5652` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.9706` n `235` status `ready` deltaP `2.1471` edge `4.7505` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.8229` n `83` status `ready` deltaP `-6.1034` edge `2.9702` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `5.5784` n `83` status `ready` deltaP `41.9344` edge `0.2264` maxDD `-0.2877`
- `risk_on_high->fx_24h` score `5.4887` n `54` status `ready` deltaP `55.5555` edge `0.1003` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.4887` n `54` status `ready` deltaP `55.5555` edge `0.1003` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.9874` n `83` status `ready` deltaP `28.9324` edge `0.2902` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.8052` n `83` status `ready` deltaP `13.7864` edge `0.3696` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.2922` n `54` status `ready` deltaP `19.6928` edge `0.0125` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2922` n `54` status `ready` deltaP `19.6928` edge `0.0125` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7471` n `83` status `ready` deltaP `16.4671` edge `-0.0033` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6164` n `83` status `ready` deltaP `13.8626` edge `0.0102` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.3007` n `83` status `ready` deltaP `9.7702` edge `0.001` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2387` n `83` status `ready` deltaP `13.9141` edge `0.0008` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `0.009` n `54` status `ready` deltaP `6.8474` edge `0.0029` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
