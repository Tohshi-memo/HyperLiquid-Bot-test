# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T20:52:54.896262+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12831`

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

- `news_risk_high->unknown_24h` score `856.3223` n `74` status `ready` deltaP `3.2986` edge `71.3382` maxDD `0.0`
- `market_context_high->unknown_4h` score `145.535` n `152` status `ready` deltaP `5.5118` edge `12.1001` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.624` n `72` status `ready` deltaP `33.507` edge `0.5704` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `5.2694` n `72` status `ready` deltaP `22.0487` edge `0.5302` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `4.3321` n `72` status `ready` deltaP `17.3611` edge `0.4048` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0533` n `72` status `ready` deltaP `37.6736` edge `0.0438` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6078` n `72` status `ready` deltaP `17.8819` edge `0.1088` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.2519` n `152` status `ready` deltaP `14.7946` edge `0.114` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.0477` n `74` status `ready` deltaP `23.7753` edge `-0.0301` maxDD `-0.2877`
- `risk_on_high->metal_1h` score `0.9143` n `35` status `ready` deltaP `12.7331` edge `0.0055` maxDD `-0.1355`
- `risk_on_and_context->metal_1h` score `0.9143` n `35` status `ready` deltaP `12.7331` edge `0.0055` maxDD `-0.1355`
- `market_context_high->metal_4h` score `0.9088` n `152` status `ready` deltaP `17.6749` edge `0.0204` maxDD `-2.3332`
- `news_risk_high->metal_4h` score `0.8732` n `74` status `ready` deltaP `17.7282` edge `-0.0022` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8354` n `74` status `ready` deltaP `18.5028` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7108` n `74` status `ready` deltaP `12.4575` edge `0.002` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5504` n `152` status `ready` deltaP `11.9304` edge `0.013` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5443` n `164` status `ready` deltaP `14.8934` edge `0.0081` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.1046` n `164` status `ready` deltaP `11.746` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0511` n `74` status `ready` deltaP `4.9725` edge `-0.003` maxDD `-0.221`
- `risk_on_high->commodity_1h` score `-0.0984` n `35` status `ready` deltaP `3.2121` edge `-0.0053` maxDD `-0.2782`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
