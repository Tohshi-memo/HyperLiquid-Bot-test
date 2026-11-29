# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T20:52:26.430081+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9078`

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

- `market_context_high->equity_24h` score `1.9527` n `68` status `ready` deltaP `16.0335` edge `0.0755` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `1.4624` n `68` status `ready` deltaP `30.3104` edge `0.0472` maxDD `-3.9424`
- `market_context_high->fx_24h` score `0.7377` n `68` status `ready` deltaP `16.4522` edge `0.0126` maxDD `-0.5496`
- `market_context_high->index_24h` score `0.478` n `68` status `ready` deltaP `13.4293` edge `0.003` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3587` n `83` status `ready` deltaP `10.084` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0174` n `83` status `ready` deltaP `5.4364` edge `0.0048` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3782` n `83` status `ready` deltaP `1.2084` edge `-0.0007` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3851` n `83` status `ready` deltaP `-1.5006` edge `0.0071` maxDD `-0.3844`
- `market_context_high->index_1h` score `-0.6721` n `83` status `ready` deltaP `-4.3593` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8538` n `68` status `ready` deltaP `4.1973` edge `-0.0327` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9992` n `83` status `ready` deltaP `-0.922` edge `-0.0035` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2752` n `83` status `ready` deltaP `-4.188` edge `-0.0425` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.2159` n `83` status `ready` deltaP `-23.7695` edge `0.0135` maxDD `-1.4638`
- `market_context_high->index_4h` score `-2.3675` n `83` status `ready` deltaP `-17.2091` edge `-0.014` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.6017` n `83` status `ready` deltaP `-9.7846` edge `-0.0695` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-4.4773` n `83` status `ready` deltaP `-11.78` edge `-0.0909` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.608` n `83` status `ready` deltaP `-5.3482` edge `-0.078` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-6.0308` n `83` status `ready` deltaP `-14.3262` edge `-0.1507` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.5299` n `83` status `ready` deltaP `-23.7547` edge `-0.4198` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.1413` n `68` status `ready` deltaP `-27.3285` edge `-0.3956` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
