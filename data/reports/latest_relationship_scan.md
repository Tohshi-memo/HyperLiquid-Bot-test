# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T17:07:32.740114+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12637`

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

- `news_risk_high->unknown_24h` score `1061.7599` n `32` status `ready` deltaP `9.3588` edge `88.4176` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.7901` n `74` status `ready` deltaP `-3.5078` edge `1.7835` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.6303` n `32` status `ready` deltaP `43.1434` edge `0.1105` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2566` n `32` status `ready` deltaP `42.8076` edge `-0.014` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6003` n `32` status `ready` deltaP `32.8964` edge `0.0227` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `1.1777` n `74` status `ready` deltaP `21.2343` edge `-0.0002` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.6879` n `74` status `ready` deltaP `16.6735` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5898` n `74` status `ready` deltaP `10.9605` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_24h` score `0.5821` n `124` status `ready` deltaP `15.0235` edge `0.0347` maxDD `-1.2412`
- `market_context_high->equity_24h` score `0.4066` n `124` status `ready` deltaP `10.1107` edge `0.3765` maxDD `-17.009`
- `market_context_high->metal_24h` score `0.3386` n `124` status `ready` deltaP `8.9366` edge `0.0681` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1827` n `74` status `ready` deltaP `7.3677` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2282` n `74` status `ready` deltaP `5.7008` edge `0.0313` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2625` n `74` status `ready` deltaP `-0.7566` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3506` n `132` status `ready` deltaP `4.1327` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.3746` n `132` status `ready` deltaP `3.4613` edge `0.0008` maxDD `-0.752`
- `market_context_high->commodity_4h` score `-0.5942` n `124` status `ready` deltaP `8.6447` edge `-0.0029` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.6271` n `124` status `ready` deltaP `2.1145` edge `0.0112` maxDD `-0.7887`
- `news_risk_high->crypto_major_1h` score `-0.6605` n `74` status `ready` deltaP `1.9583` edge `-0.0027` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7529` n `132` status `ready` deltaP `-1.3655` edge `-0.0025` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
