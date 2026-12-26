# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T17:22:31.444032+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12631`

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

- `news_risk_high->unknown_24h` score `1059.5603` n `32` status `ready` deltaP `9.3588` edge `88.2343` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8297` n `74` status `ready` deltaP `-3.5078` edge `1.7868` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.6478` n `32` status `ready` deltaP `43.3167` edge `0.1108` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2566` n `32` status `ready` deltaP `42.8076` edge `-0.014` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5991` n `32` status `ready` deltaP `32.8964` edge `0.0226` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `1.1643` n `74` status `ready` deltaP `21.0819` edge `-0.0003` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.6867` n `74` status `ready` deltaP `16.6735` edge `0.004` maxDD `-0.3012`
- `market_context_high->index_24h` score `0.6764` n `123` status `ready` deltaP `15.5021` edge `0.0352` maxDD `-1.2412`
- `news_risk_high->fx_1h` score `0.5898` n `74` status `ready` deltaP `10.9605` edge `0.0019` maxDD `-0.0655`
- `market_context_high->equity_24h` score `0.515` n `123` status `ready` deltaP `10.5959` edge `0.383` maxDD `-17.009`
- `market_context_high->metal_24h` score `0.3972` n `123` status `ready` deltaP `9.4743` edge `0.0694` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1827` n `74` status `ready` deltaP `7.3677` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2391` n `74` status `ready` deltaP `5.5511` edge `0.0309` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2702` n `74` status `ready` deltaP `-0.9063` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_1h` score `-0.3417` n `132` status `ready` deltaP `4.0691` edge `0.0009` maxDD `-0.7468`
- `market_context_high->metal_1h` score `-0.3498` n `132` status `ready` deltaP `4.1327` edge `0.0063` maxDD `-0.9622`
- `market_context_high->index_4h` score `-0.6041` n `123` status `ready` deltaP `2.5406` edge `0.0113` maxDD `-0.7887`
- `market_context_high->commodity_4h` score `-0.6165` n `123` status `ready` deltaP `8.2317` edge `-0.003` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6621` n `74` status `ready` deltaP `1.9583` edge `-0.0029` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7529` n `132` status `ready` deltaP `-1.3655` edge `-0.0025` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
