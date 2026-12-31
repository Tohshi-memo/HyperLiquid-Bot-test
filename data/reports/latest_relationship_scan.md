# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T13:52:43.010260+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12510`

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

- `news_risk_high->unknown_24h` score `410.8466` n `83` status `ready` deltaP `0.3472` edge `34.2349` maxDD `0.0`
- `risk_on_high->unknown_24h` score `410.123` n `54` status `ready` deltaP `0.3472` edge `34.1746` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `410.123` n `54` status `ready` deltaP `0.3472` edge `34.1746` maxDD `0.0`
- `market_context_high->unknown_24h` score `333.0914` n `225` status `ready` deltaP `0.3472` edge `27.7553` maxDD `0.0`
- `risk_on_high->unknown_4h` score `171.9694` n `54` status `ready` deltaP `6.4024` edge `14.2881` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `171.9694` n `54` status `ready` deltaP `6.4024` edge `14.2881` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.1194` n `235` status `ready` deltaP `2.1471` edge `8.5129` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.8154` n `83` status `ready` deltaP `-6.5525` edge `4.5559` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.1545` n `54` status `ready` deltaP `-5.7939` edge `1.5785` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.1545` n `54` status `ready` deltaP `-5.7939` edge `1.5785` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.2273` n `235` status `ready` deltaP `2.0863` edge `0.9487` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.8959` n `54` status `ready` deltaP `59.8958` edge `0.1053` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.8959` n `54` status `ready` deltaP `59.8958` edge `0.1053` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.6637` n `83` status `ready` deltaP `37.9413` edge `0.1768` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `2.9207` n `83` status `ready` deltaP `3.9928` edge `0.2332` maxDD `-0.6475`
- `news_risk_high->equity_24h` score `1.5565` n `83` status `ready` deltaP `18.0639` edge `0.3092` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.3525` n `83` status `ready` deltaP `24.0713` edge `0.2412` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.3397` n `54` status `ready` deltaP `20.3026` edge `0.0124` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3397` n `54` status `ready` deltaP `20.3026` edge `0.0124` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7845` n `83` status `ready` deltaP `16.6195` edge `-0.0012` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
