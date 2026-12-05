# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T02:07:28.217077+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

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

- `market_context_high->unknown_4h` score `362.5745` n `106` status `ready` deltaP `1.7717` edge `30.2094` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `11.5251` n `106` status `ready` deltaP `20.817` edge `2.1286` maxDD `-48.5179`
- `market_context_high->equity_24h` score `9.7694` n `106` status `ready` deltaP `20.1094` edge `0.6997` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.814` n `106` status `ready` deltaP `40.7625` edge `0.3051` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `5.097` n `106` status `ready` deltaP `21.2667` edge `0.9023` maxDD `-20.2497`
- `market_context_high->index_24h` score `2.9167` n `106` status `ready` deltaP `22.9396` edge `0.0988` maxDD `-0.0269`
- `market_context_high->fx_1h` score `0.4665` n `106` status `ready` deltaP `12.9223` edge `0.002` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `-0.0597` n `106` status `ready` deltaP `2.4686` edge `0.1604` maxDD `-12.094`
- `market_context_high->crypto_alt_4h` score `-0.1208` n `106` status `ready` deltaP `9.4512` edge `0.5579` maxDD `-39.5783`
- `market_context_high->fx_24h` score `-0.2315` n `106` status `ready` deltaP `15.9788` edge `0.0435` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.2502` n `106` status `ready` deltaP `5.7927` edge `0.0003` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3328` n `106` status `ready` deltaP `1.8557` edge `0.0011` maxDD `-1.1581`
- `market_context_high->equity_4h` score `-0.4124` n `106` status `ready` deltaP `0.7824` edge `0.1363` maxDD `-6.2178`
- `market_context_high->index_1h` score `-0.6616` n `106` status `ready` deltaP `-5.0757` edge `0.0002` maxDD `-0.4281`
- `market_context_high->equity_1h` score `-0.9691` n `106` status `ready` deltaP `-3.6973` edge `-0.0068` maxDD `-3.7569`
- `market_context_high->crypto_alt_1h` score `-1.1658` n `106` status `ready` deltaP `-2.2484` edge `0.0978` maxDD `-14.9154`
- `market_context_high->commodity_4h` score `-1.3567` n `106` status `ready` deltaP `-3.3565` edge `0.0439` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.5861` n `106` status `ready` deltaP `-9.8712` edge `0.0192` maxDD `-0.8722`
- `market_context_high->metal_1h` score `-1.6694` n `106` status `ready` deltaP `-9.1939` edge `-0.0151` maxDD `-1.0176`
- `market_context_high->metal_4h` score `-2.7731` n `106` status `ready` deltaP `-15.0742` edge `-0.0374` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
