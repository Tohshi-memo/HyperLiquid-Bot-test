# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T19:07:26.579120+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9090`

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

- `market_context_high->equity_24h` score `4.7648` n `72` status `ready` deltaP `17.0139` edge `0.3033` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.8096` n `72` status `ready` deltaP `14.4097` edge `0.0241` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4956` n `72` status `ready` deltaP `14.2361` edge `0.009` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2704` n `87` status `ready` deltaP `8.3695` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.128` n `87` status `ready` deltaP `6.4742` edge `0.0071` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0179` n `72` status `ready` deltaP `26.2153` edge `-0.0214` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.3987` n `87` status `ready` deltaP `-1.6226` edge `0.0068` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.4174` n `87` status `ready` deltaP `0.5747` edge `-0.0015` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.5595` n `72` status `ready` deltaP `6.0764` edge `-0.0075` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.6641` n `87` status `ready` deltaP `-4.2209` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7059` n `87` status `ready` deltaP `1.3492` edge `0.0058` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1313` n `87` status `ready` deltaP `-1.9168` edge `-0.0392` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1765` n `87` status `ready` deltaP `-14.1207` edge `-0.0101` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3927` n `87` status `ready` deltaP `-7.6691` edge `-0.0568` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4604` n `87` status `ready` deltaP `-23.8103` edge `0.0011` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9911` n `87` status `ready` deltaP `-8.9133` edge `-0.0695` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.3132` n `87` status `ready` deltaP `-2.828` edge `-0.057` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.7214` n `87` status `ready` deltaP `-11.9726` edge `-0.1406` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.0019` n `87` status `ready` deltaP `-21.0541` edge `-0.3938` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-17.184` n `72` status `ready` deltaP `-22.9167` edge `-0.2619` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
