# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T14:07:32.106143+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10456`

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

- `market_context_high->unknown_24h` score `665.2103` n `39` status `ready` deltaP `2.0833` edge `55.4203` maxDD `0.0`
- `market_context_high->unknown_4h` score `218.409` n `57` status `ready` deltaP `4.3432` edge `18.1823` maxDD `-0.5073`
- `market_context_high->equity_24h` score `23.9566` n `39` status `ready` deltaP `35.9375` edge `1.7568` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `17.9083` n `39` status `ready` deltaP `37.8873` edge `1.2468` maxDD `-0.2287`
- `market_context_high->unknown_1h` score `17.5607` n `57` status `ready` deltaP `2.6474` edge `1.4528` maxDD `-0.231`
- `market_context_high->crypto_major_24h` score `9.0722` n `39` status `ready` deltaP `19.538` edge `0.8724` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.1205` n `39` status `ready` deltaP `17.8286` edge `0.1882` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.054` n `39` status `ready` deltaP `24.7997` edge `0.1279` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8289` n `57` status `ready` deltaP `12.0881` edge `0.2416` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.1429` n `39` status `ready` deltaP `27.4439` edge `0.0328` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `2.0499` n `57` status `ready` deltaP `7.8172` edge `0.4762` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6966` n `57` status `ready` deltaP `16.2094` edge `0.0581` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6182` n `57` status `ready` deltaP `22.0074` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4256` n `57` status `ready` deltaP `12.3437` edge `0.0791` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.6092` n `57` status `ready` deltaP `3.7452` edge `0.121` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.486` n `57` status `ready` deltaP `14.6733` edge `0.0024` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0125` n `57` status `ready` deltaP `5.883` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3709` n `57` status `ready` deltaP `1.7891` edge `0.0106` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8286` n `57` status `ready` deltaP `-7.8947` edge `0.0013` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.8773` n `57` status `ready` deltaP `-1.7945` edge `0.0204` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
