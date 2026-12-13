# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T10:52:26.849516+00:00`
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

- `market_context_high->unknown_24h` score `1019.475` n `33` status `ready` deltaP `2.2569` edge `84.9412` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.665` n `57` status `ready` deltaP `4.3432` edge `16.3703` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.1956` n `33` status `ready` deltaP `38.1944` edge `2.095` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.6145` n `33` status `ready` deltaP `37.5947` edge `1.3076` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.1572` n `33` status `ready` deltaP `14.9306` edge `0.9102` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9661` n `33` status `ready` deltaP `22.1118` edge `0.1385` maxDD `-0.432`
- `market_context_high->fx_24h` score `2.2763` n `33` status `ready` deltaP `28.3618` edge `0.0378` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `2.2384` n `57` status `ready` deltaP `10.1064` edge `0.2056` maxDD `-3.5821`
- `market_context_high->metal_24h` score `1.7757` n `33` status `ready` deltaP `12.6263` edge `0.1905` maxDD `-1.0949`
- `market_context_high->unknown_1h` score `1.7291` n `57` status `ready` deltaP `2.7971` edge `0.1325` maxDD `-0.231`
- `market_context_high->metal_4h` score `1.67` n `57` status `ready` deltaP `16.0569` edge `0.0569` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.5804` n `57` status `ready` deltaP `21.5501` edge `0.0192` maxDD `-0.1598`
- `market_context_high->crypto_major_4h` score `1.5545` n `57` status `ready` deltaP `5.8355` edge `0.4259` maxDD `-13.5743`
- `market_context_high->crypto_alt_1h` score `1.2697` n `57` status `ready` deltaP `11.8946` edge `0.0691` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.5319` n `57` status `ready` deltaP `3.7452` edge `0.1111` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4452` n `57` status `ready` deltaP `14.2242` edge `0.002` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.4982` n `57` status `ready` deltaP `-0.1926` edge `0.0075` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8216` n `57` status `ready` deltaP `-7.745` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.3346` n `57` status `ready` deltaP `-3.7762` edge `-0.0045` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
