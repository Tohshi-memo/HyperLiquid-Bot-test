# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T18:52:32.977423+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12372`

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

- `news_risk_high->unknown_24h` score `1045.4218` n `32` status `ready` deltaP `9.0121` edge `87.0584` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.7493` n `74` status `ready` deltaP `-3.2084` edge `1.7781` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.7466` n `32` status `ready` deltaP `44.3566` edge `0.1121` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2566` n `32` status `ready` deltaP `42.8076` edge `-0.014` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5503` n `32` status `ready` deltaP `32.3765` edge `0.022` maxDD `-0.0254`
- `market_context_high->equity_24h` score `1.7795` n `117` status `ready` deltaP `13.6812` edge `0.4197` maxDD `-17.009`
- `market_context_high->index_24h` score `1.1975` n `117` status `ready` deltaP `18.5457` edge `0.0375` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.1777` n `74` status `ready` deltaP `21.2343` edge `-0.0002` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.756` n `117` status `ready` deltaP `12.8931` edge `0.0765` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.6623` n `74` status `ready` deltaP `16.3686` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5647` n `74` status `ready` deltaP `10.6611` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1741` n `74` status `ready` deltaP `7.218` edge `-0.0022` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.2335` n `127` status `ready` deltaP `6.2497` edge `0.0071` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.2376` n `127` status `ready` deltaP `5.9774` edge `0.0014` maxDD `-0.7365`
- `news_risk_high->index_1h` score `-0.278` n `74` status `ready` deltaP `-1.056` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2905` n `74` status `ready` deltaP `5.2517` edge `0.0263` maxDD `-3.8849`
- `market_context_high->commodity_4h` score `-0.5769` n `120` status `ready` deltaP `8.9939` edge `-0.003` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.6039` n `120` status `ready` deltaP `2.5` edge `0.0116` maxDD `-0.7887`
- `news_risk_high->crypto_major_1h` score `-0.744` n `74` status `ready` deltaP `1.5092` edge `-0.0104` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7526` n `127` status `ready` deltaP `-1.3308` edge `-0.0027` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
