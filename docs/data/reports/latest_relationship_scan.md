# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T11:22:25.760173+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9558`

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

- `market_context_high->unknown_24h` score `1018.1466` n `33` status `ready` deltaP `2.2569` edge `84.8305` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.9974` n `57` status `ready` deltaP `4.3432` edge `16.398` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.1282` n `33` status `ready` deltaP `37.8472` edge `2.0917` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.7189` n `33` status `ready` deltaP `37.5947` edge `1.3163` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.3144` n `33` status `ready` deltaP `14.9306` edge `0.9233` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9673` n `33` status `ready` deltaP `22.1118` edge `0.1386` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.3492` n `57` status `ready` deltaP `10.4113` edge `0.2128` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.2449` n `33` status `ready` deltaP `28.0145` edge `0.0375` maxDD `-0.3081`
- `market_context_high->metal_24h` score `1.7553` n `33` status `ready` deltaP `12.2791` edge `0.1902` maxDD `-1.0949`
- `market_context_high->unknown_1h` score `1.7219` n `57` status `ready` deltaP `2.6474` edge `0.1329` maxDD `-0.231`
- `market_context_high->metal_4h` score `1.6712` n `57` status `ready` deltaP `16.0569` edge `0.057` maxDD `-0.3158`
- `market_context_high->crypto_major_4h` score `1.6436` n `57` status `ready` deltaP `6.1404` edge `0.4353` maxDD `-13.5743`
- `market_context_high->fx_4h` score `1.5938` n `57` status `ready` deltaP `21.7025` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.2984` n `57` status `ready` deltaP `12.0443` edge `0.0705` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.56` n `57` status `ready` deltaP `4.0446` edge `0.1127` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4572` n `57` status `ready` deltaP `14.3739` edge `0.002` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0038` n `57` status `ready` deltaP `5.5836` edge `0.0014` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.4784` n `57` status `ready` deltaP `0.1123` edge `0.008` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8216` n `57` status `ready` deltaP `-7.745` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.261` n `57` status `ready` deltaP `-3.4714` edge `-0.0004` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
