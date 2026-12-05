# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T08:22:27.461882+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6606`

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

- `market_context_high->unknown_4h` score `632.0737` n `81` status `ready` deltaP `2.5764` edge `52.6623` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `36.3374` n `81` status `ready` deltaP `38.8696` edge `3.1364` maxDD `-23.0597`
- `market_context_high->equity_24h` score `15.5258` n `81` status `ready` deltaP `24.0548` edge `1.1531` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `12.7225` n `81` status `ready` deltaP `33.2368` edge `2.1623` maxDD `-52.5565`
- `market_context_high->crypto_major_4h` score `10.4321` n `81` status `ready` deltaP `36.5891` edge `1.198` maxDD `-5.6916`
- `market_context_high->commodity_24h` score `7.1285` n `81` status `ready` deltaP `41.6088` edge `0.409` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `4.3647` n `81` status `ready` deltaP `19.3654` edge `0.7847` maxDD `-20.005`
- `market_context_high->index_24h` score `4.1116` n `81` status `ready` deltaP `28.8194` edge `0.1505` maxDD `0.0`
- `market_context_high->equity_4h` score `2.0165` n `81` status `ready` deltaP `11.3614` edge `0.2168` maxDD `-3.2931`
- `market_context_high->crypto_major_1h` score `0.9048` n `81` status `ready` deltaP `7.3908` edge `0.2027` maxDD `-8.2112`
- `market_context_high->fx_1h` score `0.5821` n `81` status `ready` deltaP `11.3181` edge `0.0014` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.2589` n `81` status `ready` deltaP `5.2827` edge `0.0626` maxDD `-1.0997`
- `market_context_high->index_4h` score `-0.0051` n `81` status `ready` deltaP `1.6523` edge `0.0329` maxDD `-0.214`
- `market_context_high->commodity_1h` score `-0.0902` n `81` status `ready` deltaP `6.4168` edge `0.0018` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.1894` n `81` status `ready` deltaP `-2.0367` edge `0.1433` maxDD `-8.6537`
- `market_context_high->fx_4h` score `-0.2196` n `81` status `ready` deltaP `8.2693` edge `-0.0029` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.312` n `81` status `ready` deltaP `0.4288` edge `0.0022` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.5477` n `81` status `ready` deltaP `14.9498` edge `0.0344` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7326` n `81` status `ready` deltaP `-1.5173` edge `0.0001` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.6375` n `81` status `ready` deltaP `-8.5865` edge `-0.0167` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
