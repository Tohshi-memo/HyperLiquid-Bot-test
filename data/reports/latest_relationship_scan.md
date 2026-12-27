# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T13:07:35.261315+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11611`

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

- `news_risk_high->unknown_24h` score `939.0185` n `74` status `ready` deltaP `6.7708` edge `78.2064` maxDD `0.0`
- `market_context_high->unknown_4h` score `62.5134` n `121` status `ready` deltaP `4.4522` edge `5.1887` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.3726` n `52` status `ready` deltaP `26.4289` edge `1.0096` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.5203` n `52` status `ready` deltaP `15.9588` edge `0.8465` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2511` n `52` status `ready` deltaP `31.851` edge `0.6337` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2446` n `74` status `ready` deltaP `-3.9569` edge `0.4077` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.7992` n `52` status `ready` deltaP `33.8675` edge `0.048` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.0467` n `121` status `ready` deltaP `20.6498` edge `0.1412` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.9556` n `52` status `ready` deltaP `16.3194` edge `0.1482` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.6606` n `74` status `ready` deltaP `29.1572` edge `-0.0149` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.028` n `74` status `ready` deltaP `19.5575` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7403` n `74` status `ready` deltaP `17.2833` edge `0.0044` maxDD `-0.3012`
- `market_context_high->index_4h` score `0.6458` n `121` status `ready` deltaP `12.762` edge `0.0154` maxDD `-0.7333`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `market_context_high->crypto_alt_4h` score `0.615` n `121` status `ready` deltaP `10.2663` edge `0.1108` maxDD `-6.2396`
- `market_context_high->metal_4h` score `0.5556` n `121` status `ready` deltaP `13.6049` edge `0.0181` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.5037` n `133` status `ready` deltaP `14.3859` edge `0.0081` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.3908` n `52` status `ready` deltaP `15.9188` edge `0.0154` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.2684` n `133` status `ready` deltaP `13.7635` edge `0.0022` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0698` n `74` status `ready` deltaP `5.2719` edge `-0.0026` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
