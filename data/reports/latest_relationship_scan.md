# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T11:07:40.868264+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11542`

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

- `news_risk_high->unknown_24h` score `1002.0701` n `70` status `ready` deltaP `6.7708` edge `83.4607` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.9381` n `113` status `ready` deltaP `3.9256` edge `4.7276` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `12.0021` n `52` status `ready` deltaP `27.8178` edge `1.0528` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `10.0875` n `52` status `ready` deltaP `17.3477` edge `0.8845` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.1407` n `52` status `ready` deltaP `31.851` edge `0.6245` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2314` n `74` status `ready` deltaP `-4.1066` edge `0.4076` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.7812` n `52` status `ready` deltaP `33.8675` edge `0.0465` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.3299` n `113` status `ready` deltaP `22.2993` edge `0.1538` maxDD `-5.9976`
- `market_context_high->metal_24h` score `2.0787` n `52` status `ready` deltaP `17.7083` edge `0.1492` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.7149` n `70` status `ready` deltaP `29.8512` edge `-0.015` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `market_context_high->crypto_alt_4h` score `0.6346` n `113` status `ready` deltaP `9.6266` edge `0.1167` maxDD `-6.2396`
- `news_risk_high->fx_1h` score `0.6018` n `74` status `ready` deltaP `11.1102` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5464` n `113` status `ready` deltaP `11.4302` edge `0.016` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4562` n `113` status `ready` deltaP `12.1667` edge `0.0194` maxDD `-2.3332`
- `market_context_high->fx_24h` score `0.437` n `52` status `ready` deltaP `16.6133` edge `0.0167` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3686` n `125` status `ready` deltaP `15.0012` edge `0.0023` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
