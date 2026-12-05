# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T09:52:25.776459+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6634`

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

- `market_context_high->unknown_4h` score `455.6058` n `75` status `ready` deltaP `2.4777` edge `37.9573` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `42.1672` n `75` status `ready` deltaP `44.9931` edge `3.4467` maxDD `-14.2842`
- `market_context_high->crypto_major_4h` score `18.228` n `75` status `ready` deltaP `42.3089` edge `1.2956` maxDD `-3.3591`
- `market_context_high->crypto_alt_24h` score `17.6679` n `75` status `ready` deltaP `38.9652` edge `2.5246` maxDD `-35.8731`
- `market_context_high->equity_24h` score `17.5541` n `75` status `ready` deltaP `25.8611` edge `1.3055` maxDD `-0.2051`
- `market_context_high->commodity_24h` score `7.4818` n `75` status `ready` deltaP `41.4653` edge `0.4394` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `5.8395` n `75` status `ready` deltaP `24.0976` edge `0.8692` maxDD `-16.1619`
- `market_context_high->index_24h` score `4.3797` n `75` status `ready` deltaP `29.8611` edge `0.1659` maxDD `0.0`
- `market_context_high->equity_4h` score `3.3106` n `75` status `ready` deltaP `16.435` edge `0.2536` maxDD `-2.3162`
- `market_context_high->crypto_major_1h` score `1.343` n `75` status `ready` deltaP `9.9062` edge `0.2305` maxDD `-7.2824`
- `market_context_high->fx_1h` score `0.499` n `75` status `ready` deltaP `13.5928` edge `0.0017` maxDD `-0.2674`
- `market_context_high->crypto_alt_1h` score `0.3783` n `75` status `ready` deltaP `0.8722` edge `0.1673` maxDD `-7.3023`
- `market_context_high->index_4h` score `0.3703` n `75` status `ready` deltaP `5.7296` edge `0.037` maxDD `-0.214`
- `market_context_high->commodity_4h` score `0.3467` n `75` status `ready` deltaP `5.6606` edge `0.0674` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.0086` n `75` status `ready` deltaP `10.878` edge `-0.0031` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.1307` n `75` status `ready` deltaP `5.5788` edge `0.0022` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.2917` n `75` status `ready` deltaP `0.7745` edge `0.0025` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.6155` n `75` status `ready` deltaP `14.5069` edge `0.0317` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.752` n `75` status `ready` deltaP `-2.3553` edge `0.0032` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.8056` n `75` status `ready` deltaP `-10.4631` edge `-0.0182` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
