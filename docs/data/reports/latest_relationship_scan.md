# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T12:22:34.561458+00:00`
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

- `news_risk_high->unknown_24h` score `949.8022` n `74` status `ready` deltaP `6.5972` edge `79.1062` maxDD `0.0`
- `market_context_high->unknown_4h` score `73.3019` n `118` status `ready` deltaP `4.2631` edge `6.089` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.6195` n `52` status `ready` deltaP `26.9498` edge `1.0267` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.7396` n `52` status `ready` deltaP `16.4797` edge `0.8613` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2175` n `52` status `ready` deltaP `31.851` edge `0.6309` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2314` n `74` status `ready` deltaP `-4.1066` edge `0.4076` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.792` n `52` status `ready` deltaP `33.8675` edge `0.0474` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.0881` n `118` status `ready` deltaP `20.5819` edge `0.1451` maxDD `-5.9976`
- `market_context_high->metal_24h` score `2.0021` n `52` status `ready` deltaP `16.8403` edge `0.1486` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.7071` n `74` status `ready` deltaP `29.6781` edge `-0.0145` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0645` n `74` status `ready` deltaP `20.0148` edge `-0.0015` maxDD `-0.4576`
- `market_context_high->crypto_alt_4h` score `0.7548` n `118` status `ready` deltaP `11.0841` edge `0.117` maxDD `-6.2396`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.617` n `118` status `ready` deltaP `12.3579` edge `0.0157` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.5394` n `118` status `ready` deltaP `13.3268` edge `0.0186` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.5373` n `130` status `ready` deltaP `14.7605` edge `0.0084` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.4225` n `52` status `ready` deltaP `16.4396` edge `0.016` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3382` n `130` status `ready` deltaP `14.6361` edge `0.0022` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
