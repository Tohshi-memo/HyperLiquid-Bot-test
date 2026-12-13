# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T11:07:24.435353+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9630`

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

- `market_context_high->unknown_24h` score `1020.4794` n `33` status `ready` deltaP `2.2569` edge `85.0249` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.641` n `57` status `ready` deltaP `4.3432` edge `16.3683` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.1613` n `33` status `ready` deltaP `38.0208` edge `2.0933` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.6709` n `33` status `ready` deltaP `37.5947` edge `1.3123` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.2388` n `33` status `ready` deltaP `14.9306` edge `0.917` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9661` n `33` status `ready` deltaP `22.1118` edge `0.1385` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.3022` n `57` status `ready` deltaP `10.2589` edge `0.2099` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.2612` n `33` status `ready` deltaP `28.1882` edge `0.0377` maxDD `-0.3081`
- `market_context_high->metal_24h` score `1.7651` n `33` status `ready` deltaP `12.4527` edge `0.1903` maxDD `-1.0949`
- `market_context_high->unknown_1h` score `1.6991` n `57` status `ready` deltaP `2.6474` edge `0.131` maxDD `-0.231`
- `market_context_high->metal_4h` score `1.67` n `57` status `ready` deltaP `16.0569` edge `0.0569` maxDD `-0.3158`
- `market_context_high->crypto_major_4h` score `1.6037` n `57` status `ready` deltaP `5.988` edge `0.4312` maxDD `-13.5743`
- `market_context_high->fx_4h` score `1.5938` n `57` status `ready` deltaP `21.7025` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.2948` n `57` status `ready` deltaP `12.0443` edge `0.0702` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.5491` n `57` status `ready` deltaP `3.8949` edge `0.1123` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.444` n `57` status `ready` deltaP `14.2242` edge `0.0019` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.4887` n `57` status `ready` deltaP `-0.0401` edge `0.0077` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8216` n `57` status `ready` deltaP `-7.745` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.2984` n `57` status `ready` deltaP `-3.6238` edge `-0.0025` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
