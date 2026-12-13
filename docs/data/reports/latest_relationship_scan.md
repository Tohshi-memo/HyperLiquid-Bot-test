# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T10:37:48.995151+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9590`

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

- `market_context_high->unknown_24h` score `1018.5294` n `33` status `ready` deltaP `2.2569` edge `84.8624` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.6914` n `57` status `ready` deltaP `4.3432` edge `16.3725` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2214` n `33` status `ready` deltaP `38.3681` edge `2.096` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.5473` n `33` status `ready` deltaP `37.5947` edge `1.302` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.0636` n `33` status `ready` deltaP `14.9306` edge `0.9024` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9649` n `33` status `ready` deltaP `22.1118` edge `0.1384` maxDD `-0.432`
- `market_context_high->fx_24h` score `2.2926` n `33` status `ready` deltaP `28.5354` edge `0.038` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `2.183` n `57` status `ready` deltaP `9.954` edge `0.202` maxDD `-3.5821`
- `market_context_high->metal_24h` score `1.7749` n `33` status `ready` deltaP `12.6263` edge `0.1904` maxDD `-1.0949`
- `market_context_high->unknown_1h` score `1.7639` n `57` status `ready` deltaP `2.9468` edge `0.1344` maxDD `-0.231`
- `market_context_high->metal_4h` score `1.6566` n `57` status `ready` deltaP `15.9045` edge `0.0568` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.5804` n `57` status `ready` deltaP `21.5501` edge `0.0192` maxDD `-0.1598`
- `market_context_high->crypto_major_4h` score `1.5153` n `57` status `ready` deltaP `5.6831` edge `0.4219` maxDD `-13.5743`
- `market_context_high->crypto_alt_1h` score `1.2505` n `57` status `ready` deltaP `11.7449` edge `0.0685` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.5241` n `57` status `ready` deltaP `3.7452` edge `0.1101` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4572` n `57` status `ready` deltaP `14.3739` edge `0.002` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.5077` n `57` status `ready` deltaP `-0.345` edge `0.0073` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8294` n `57` status `ready` deltaP `-7.8947` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.366` n `57` status `ready` deltaP `-3.9287` edge `-0.0061` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
