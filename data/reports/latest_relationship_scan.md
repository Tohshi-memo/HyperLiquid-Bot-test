# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T12:37:35.079080+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11597`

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

- `news_risk_high->unknown_24h` score `944.3722` n `74` status `ready` deltaP `6.5972` edge `78.6537` maxDD `0.0`
- `market_context_high->unknown_4h` score `69.6686` n `119` status `ready` deltaP `4.3272` edge `5.7858` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.5384` n `52` status `ready` deltaP `26.7761` edge `1.0211` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.6657` n `52` status `ready` deltaP `16.3061` edge `0.8563` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2283` n `52` status `ready` deltaP `31.851` edge `0.6318` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2314` n `74` status `ready` deltaP `-4.1066` edge `0.4076` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.7944` n `52` status `ready` deltaP `33.8675` edge `0.0476` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.0722` n `119` status `ready` deltaP `20.6075` edge `0.1436` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.987` n `52` status `ready` deltaP `16.6667` edge `0.1485` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.692` n `74` status `ready` deltaP `29.5045` edge `-0.0146` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0524` n `74` status `ready` deltaP `19.8624` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `market_context_high->crypto_alt_4h` score `0.6831` n `119` status `ready` deltaP `10.5785` edge `0.1144` maxDD `-6.2396`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.627` n `119` status `ready` deltaP `12.4974` edge `0.0156` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.5447` n `119` status `ready` deltaP `13.4236` edge `0.0184` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.5425` n `131` status `ready` deltaP `14.8398` edge `0.0083` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.412` n `52` status `ready` deltaP `16.266` edge `0.0158` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3474` n `131` status `ready` deltaP `14.7507` edge `0.0022` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0776` n `74` status `ready` deltaP `5.4216` edge `-0.0026` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
