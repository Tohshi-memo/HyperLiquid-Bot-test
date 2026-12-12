# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T22:37:25.340689+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9827`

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

- `market_context_high->unknown_24h` score `939.9054` n `33` status `ready` deltaP `2.2569` edge `78.3104` maxDD `0.0`
- `market_context_high->unknown_4h` score `185.9886` n `52` status `ready` deltaP `4.4793` edge `15.4797` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.4097` n `33` status `ready` deltaP `40.4514` edge `2.0978` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.034` n `33` status `ready` deltaP `35.1641` edge `0.9421` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `4.3013` n `33` status `ready` deltaP `14.757` edge `0.5067` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2141` n `52` status `ready` deltaP `15.3846` edge `0.216` maxDD `-2.0577`
- `market_context_high->fx_24h` score `3.0469` n `33` status `ready` deltaP `36.8687` edge `0.0453` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.6411` n `33` status `ready` deltaP `18.8132` edge `0.1334` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.3458` n `52` status `ready` deltaP `9.4044` edge `0.4446` maxDD `-10.5245`
- `market_context_high->fx_4h` score `2.0675` n `52` status `ready` deltaP `27.2631` edge `0.0217` maxDD `-0.1598`
- `market_context_high->metal_4h` score `2.0261` n `52` status `ready` deltaP `19.4184` edge `0.06` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.6929` n `33` status `ready` deltaP `12.2791` edge `0.1822` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8338` n `52` status `ready` deltaP `7.9917` edge `0.0588` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.2785` n `52` status `ready` deltaP `1.3013` edge `0.0949` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2296` n `52` status `ready` deltaP `13.2542` edge `0.0008` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2019` n `52` status `ready` deltaP `9.4657` edge `0.0019` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5749` n `52` status `ready` deltaP `-4.2953` edge `0.0015` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.8342` n `52` status `ready` deltaP `-0.9499` edge `0.0069` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.3566` n `52` status `ready` deltaP `-4.456` edge `-0.0018` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8345` n `52` status `ready` deltaP `-13.8876` edge `-0.0028` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
