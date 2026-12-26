# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T21:07:33.767184+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12140`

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

- `news_risk_high->unknown_24h` score `1028.3479` n `32` status `ready` deltaP `8.3189` edge `85.6402` maxDD `0.0`
- `news_risk_high->unknown_1h` score `21.0601` n `74` status `ready` deltaP `-3.0587` edge `1.803` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.8906` n `32` status `ready` deltaP `45.9164` edge `0.1137` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.3157` n `32` status `ready` deltaP `43.5009` edge `-0.0137` maxDD `0.0`
- `market_context_high->equity_24h` score `3.1512` n `108` status `ready` deltaP `17.9119` edge `0.4683` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.5142` n `32` status `ready` deltaP `32.0299` edge `0.0213` maxDD `-0.0254`
- `market_context_high->index_24h` score `1.6229` n `108` status `ready` deltaP `23.3985` edge `0.0406` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.2655` n `74` status `ready` deltaP `22.3014` edge `0.0` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.1156` n `108` status `ready` deltaP `15.7231` edge `0.0876` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7245` n `74` status `ready` deltaP `17.1308` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6138` n `74` status `ready` deltaP `11.2599` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.206` n `74` status `ready` deltaP `7.8168` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.2087` n `125` status `ready` deltaP `6.5473` edge `0.0013` maxDD `-0.7365`
- `news_risk_high->crypto_alt_1h` score `-0.2859` n `74` status `ready` deltaP `5.4014` edge `0.0259` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2936` n `74` status `ready` deltaP `-1.3554` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.4907` n `125` status `ready` deltaP `4.606` edge `0.0071` maxDD `-0.9622`
- `market_context_high->commodity_4h` score `-0.6482` n `117` status `ready` deltaP `7.7118` edge `-0.0036` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6762` n `74` status `ready` deltaP `2.108` edge `-0.0057` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.7784` n `117` status `ready` deltaP `-0.8248` edge `0.0114` maxDD `-0.7887`
- `news_risk_high->crypto_alt_4h` score `-0.8989` n `74` status `ready` deltaP `12.4876` edge `0.0393` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
