# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T11:52:46.637241+00:00`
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

- `news_risk_high->unknown_24h` score `946.9829` n `73` status `ready` deltaP `6.7708` edge `78.8701` maxDD `0.0`
- `market_context_high->unknown_4h` score `80.4709` n `116` status `ready` deltaP `4.1316` edge `6.6873` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.7732` n `52` status `ready` deltaP `27.297` edge `1.0372` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.8826` n `52` status `ready` deltaP `16.8269` edge `0.8709` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.1911` n `52` status `ready` deltaP `31.851` edge `0.6287` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2698` n `74` status `ready` deltaP `-3.9569` edge `0.4098` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.7884` n `52` status `ready` deltaP `33.8675` edge `0.0471` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.1205` n `116` status `ready` deltaP `20.5215` edge `0.1482` maxDD `-5.9976`
- `market_context_high->metal_24h` score `2.0323` n `52` status `ready` deltaP `17.1875` edge `0.1488` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.7203` n `73` status `ready` deltaP `29.8587` edge `-0.0146` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `market_context_high->crypto_alt_4h` score `0.7302` n `116` status `ready` deltaP `10.7023` edge `0.1175` maxDD `-6.2396`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5947` n `116` status `ready` deltaP `12.0637` edge `0.0158` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.5142` n `116` status `ready` deltaP `12.9678` edge `0.0189` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.501` n `128` status `ready` deltaP `14.2917` edge `0.0085` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.4339` n `52` status `ready` deltaP `16.6133` edge `0.0163` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3069` n `128` status `ready` deltaP `14.245` edge `0.0022` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
