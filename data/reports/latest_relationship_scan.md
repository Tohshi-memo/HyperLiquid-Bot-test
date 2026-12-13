# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T14:37:26.269304+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10424`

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

- `market_context_high->unknown_24h` score `570.6227` n `41` status `ready` deltaP `2.0833` edge `47.538` maxDD `0.0`
- `market_context_high->unknown_4h` score `222.2036` n `57` status `ready` deltaP `4.4956` edge `18.4975` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `23.2451` n `57` status `ready` deltaP `2.6474` edge `1.9265` maxDD `-0.231`
- `market_context_high->equity_24h` score `22.796` n `41` status `ready` deltaP `35.5903` edge `1.6624` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `17.5139` n `41` status `ready` deltaP `38.0124` edge `1.2131` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.8174` n `41` status `ready` deltaP `20.9138` edge `0.842` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.23` n `41` status `ready` deltaP `19.4825` edge `0.1863` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0606` n `41` status `ready` deltaP `25.4531` edge `0.1241` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8531` n `57` status `ready` deltaP `12.2406` edge `0.2426` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0835` n `57` status `ready` deltaP `7.9697` edge `0.4795` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7002` n `57` status `ready` deltaP `16.2094` edge `0.0584` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6182` n `57` status `ready` deltaP `22.0074` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4268` n `57` status `ready` deltaP `12.3437` edge `0.0792` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4217` n `41` status `ready` deltaP `28.2224` edge `0.0313` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6131` n `57` status `ready` deltaP `3.7452` edge `0.1215` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4728` n `57` status `ready` deltaP `14.5236` edge `0.0023` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.352` n `57` status `ready` deltaP `2.094` edge `0.011` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8122` n `57` status `ready` deltaP `-7.5953` edge `0.0014` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.8303` n `57` status `ready` deltaP `-1.6421` edge `0.0233` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
