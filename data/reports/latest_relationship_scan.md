# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T13:52:25.279272+00:00`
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

- `market_context_high->unknown_24h` score `717.5087` n `38` status `ready` deltaP `2.0833` edge `59.7785` maxDD `0.0`
- `market_context_high->unknown_4h` score `209.6934` n `57` status `ready` deltaP `4.3432` edge `17.456` maxDD `-0.5073`
- `market_context_high->equity_24h` score `24.5573` n `38` status `ready` deltaP `36.1111` edge `1.8057` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.0937` n `38` status `ready` deltaP `37.8198` edge `1.2627` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.1784` n `38` status `ready` deltaP `18.7957` edge `0.8862` maxDD `-16.7312`
- `market_context_high->unknown_1h` score `8.4335` n `57` status `ready` deltaP `2.6474` edge `0.6922` maxDD `-0.231`
- `market_context_high->metal_24h` score `3.0528` n `38` status `ready` deltaP `16.9225` edge `0.1886` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0463` n `38` status `ready` deltaP `24.4335` edge `0.1297` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8047` n `57` status `ready` deltaP `11.9357` edge `0.2406` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.024` n `57` status `ready` deltaP `7.6648` edge `0.4739` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6954` n `57` status `ready` deltaP `16.2094` edge `0.058` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6182` n `57` status `ready` deltaP `22.0074` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4148` n `57` status `ready` deltaP `12.3437` edge `0.0782` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.3742` n `38` status `ready` deltaP `27.0102` edge `0.0333` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.599` n `57` status `ready` deltaP `3.7452` edge `0.1197` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4979` n `57` status `ready` deltaP `14.823` edge `0.0024` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0203` n `57` status `ready` deltaP `6.0327` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3804` n `57` status `ready` deltaP `1.6367` edge `0.0104` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8372` n `57` status `ready` deltaP `-8.0444` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.9075` n `57` status `ready` deltaP `-1.947` edge `0.0189` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
