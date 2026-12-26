# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T19:07:26.631985+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12400`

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

- `news_risk_high->unknown_24h` score `1043.0547` n `32` status `ready` deltaP `8.8388` edge `86.8623` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.7385` n `74` status `ready` deltaP `-3.2084` edge `1.7772` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.7628` n `32` status `ready` deltaP `44.5299` edge `0.1123` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2705` n `32` status `ready` deltaP `42.9809` edge `-0.014` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5491` n `32` status `ready` deltaP `32.3765` edge `0.0219` maxDD `-0.0254`
- `market_context_high->equity_24h` score `1.9404` n `116` status `ready` deltaP `14.2264` edge `0.4253` maxDD `-17.009`
- `market_context_high->index_24h` score `1.2453` n `116` status `ready` deltaP `19.0835` edge `0.0379` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.1899` n `74` status `ready` deltaP `21.3868` edge `-0.0002` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.7624` n `116` status `ready` deltaP `12.8085` edge `0.0776` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.6623` n `74` status `ready` deltaP `16.3686` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5778` n `74` status `ready` deltaP `10.8108` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1819` n `74` status `ready` deltaP `7.3677` edge `-0.0022` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.2044` n `127` status `ready` deltaP `6.6151` edge `0.0014` maxDD `-0.7365`
- `market_context_high->metal_1h` score `-0.2674` n `127` status `ready` deltaP `5.612` edge `0.007` maxDD `-0.9622`
- `news_risk_high->index_1h` score `-0.2858` n `74` status `ready` deltaP `-1.2057` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2882` n `74` status `ready` deltaP `5.2517` edge `0.0266` maxDD `-3.8849`
- `market_context_high->commodity_4h` score `-0.5753` n `120` status `ready` deltaP `8.9939` edge `-0.0028` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.6409` n `120` status `ready` deltaP `1.8191` edge `0.0114` maxDD `-0.7887`
- `news_risk_high->crypto_major_1h` score `-0.7292` n `74` status `ready` deltaP `1.6589` edge `-0.0095` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.8036` n `127` status `ready` deltaP `-1.9685` edge `-0.0027` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
