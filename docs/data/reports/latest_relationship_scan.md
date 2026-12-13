# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T12:07:27.124769+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10266`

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

- `market_context_high->unknown_24h` score `1018.143` n `33` status `ready` deltaP `2.2569` edge `84.8302` maxDD `0.0`
- `market_context_high->unknown_4h` score `199.8618` n `57` status `ready` deltaP `4.3432` edge `16.6367` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.0265` n `33` status `ready` deltaP `37.3264` edge `2.0867` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.8629` n `33` status `ready` deltaP `37.5947` edge `1.3283` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.5304` n `33` status `ready` deltaP `14.9306` edge `0.9413` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9673` n `33` status `ready` deltaP `22.1118` edge `0.1386` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.5262` n `57` status `ready` deltaP `10.8686` edge `0.2245` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.1997` n `33` status `ready` deltaP `27.4937` edge `0.0372` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `1.7914` n `57` status `ready` deltaP `6.5977` edge `0.4512` maxDD `-13.5743`
- `market_context_high->unknown_1h` score `1.7519` n `57` status `ready` deltaP `2.6474` edge `0.1354` maxDD `-0.231`
- `market_context_high->metal_24h` score `1.7228` n `33` status `ready` deltaP `11.7583` edge `0.1895` maxDD `-1.0949`
- `market_context_high->metal_4h` score `1.687` n `57` status `ready` deltaP `16.2094` edge `0.0573` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.606` n `57` status `ready` deltaP `21.8549` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.3848` n `57` status `ready` deltaP `12.4934` edge `0.0747` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.5997` n `57` status `ready` deltaP `4.1943` edge `0.1168` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4692` n `57` status `ready` deltaP `14.5236` edge `0.002` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0038` n `57` status `ready` deltaP `5.5836` edge `0.0014` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.4492` n `57` status `ready` deltaP `0.5696` edge `0.0087` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8294` n `57` status `ready` deltaP `-7.8947` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.1489` n `57` status `ready` deltaP `-3.014` edge `0.0059` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
