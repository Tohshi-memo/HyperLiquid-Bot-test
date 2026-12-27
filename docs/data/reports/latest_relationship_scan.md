# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T12:07:47.138246+00:00`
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

- `news_risk_high->unknown_24h` score `949.807` n `74` status `ready` deltaP `6.5972` edge `79.1066` maxDD `0.0`
- `market_context_high->unknown_4h` score `76.8739` n `117` status `ready` deltaP `4.1979` edge `6.3871` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.6945` n `52` status `ready` deltaP `27.1234` edge `1.0318` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.8099` n `52` status `ready` deltaP `16.6533` edge `0.866` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2055` n `52` status `ready` deltaP `31.851` edge `0.6299` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2374` n `74` status `ready` deltaP `-4.1066` edge `0.4081` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.7896` n `52` status `ready` deltaP `33.8675` edge `0.0472` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.1026` n `117` status `ready` deltaP `20.5532` edge `0.1465` maxDD `-5.9976`
- `market_context_high->metal_24h` score `2.0172` n `52` status `ready` deltaP `17.0139` edge `0.1487` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.7222` n `74` status `ready` deltaP `29.8517` edge `-0.0144` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0645` n `74` status `ready` deltaP `20.0148` edge `-0.0015` maxDD `-0.4576`
- `market_context_high->crypto_alt_4h` score `0.7446` n `117` status `ready` deltaP `10.8962` edge `0.1174` maxDD `-6.2396`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6067` n `117` status `ready` deltaP `12.2134` edge `0.0158` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.5215` n `117` status `ready` deltaP `13.0733` edge `0.0188` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.5199` n `129` status `ready` deltaP `14.5279` edge `0.0085` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.4324` n `52` status `ready` deltaP `16.6133` edge `0.0161` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3168` n `129` status `ready` deltaP `14.3678` edge `0.0022` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
