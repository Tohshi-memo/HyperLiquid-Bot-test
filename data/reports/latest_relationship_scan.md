# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T15:22:24.785541+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10414`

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

- `market_context_high->unknown_24h` score `675.9599` n `44` status `ready` deltaP `2.0833` edge `56.3161` maxDD `0.0`
- `market_context_high->unknown_4h` score `215.2448` n `57` status `ready` deltaP `4.4956` edge `17.9176` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `33.3719` n `57` status `ready` deltaP `2.7971` edge `2.7694` maxDD `-0.231`
- `market_context_high->equity_24h` score `21.192` n `44` status `ready` deltaP `35.0694` edge `1.5322` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.8377` n `44` status `ready` deltaP `38.0051` edge `1.1568` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.4464` n `44` status `ready` deltaP `22.3958` edge `0.8012` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.3736` n `44` status `ready` deltaP `21.6225` edge `0.184` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.063` n `44` status `ready` deltaP `26.2626` edge `0.1189` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8809` n `57` status `ready` deltaP `12.393` edge `0.2439` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0906` n `57` status `ready` deltaP `7.9697` edge `0.4804` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7038` n `57` status `ready` deltaP `16.2094` edge `0.0587` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6182` n `57` status `ready` deltaP `22.0074` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4879` n `57` status `ready` deltaP `12.6431` edge `0.0823` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4607` n `44` status `ready` deltaP `29.1983` edge `0.0298` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6411` n `57` status `ready` deltaP `3.8949` edge `0.1241` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4716` n `57` status `ready` deltaP `14.5236` edge `0.0022` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0038` n `57` status `ready` deltaP `5.5836` edge `0.0014` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3496` n `57` status `ready` deltaP `2.094` edge `0.0113` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8037` n `57` status `ready` deltaP `-7.4456` edge `0.0015` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.8135` n `57` status `ready` deltaP `-1.6421` edge `0.0247` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
