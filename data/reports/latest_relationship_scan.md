# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T15:52:27.322402+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10428`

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

- `market_context_high->unknown_24h` score `669.0863` n `46` status `ready` deltaP `2.0833` edge `55.7433` maxDD `0.0`
- `market_context_high->unknown_4h` score `203.9948` n `57` status `ready` deltaP `4.4956` edge `16.9801` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `33.8315` n `57` status `ready` deltaP `2.9468` edge `2.8067` maxDD `-0.231`
- `market_context_high->equity_24h` score `20.2162` n `46` status `ready` deltaP `34.7222` edge `1.4532` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.4316` n `46` status `ready` deltaP `38.1039` edge `1.1223` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.2957` n `46` status `ready` deltaP `23.4828` edge `0.7814` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.4567` n `46` status `ready` deltaP `22.8563` edge `0.1827` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0553` n `46` status `ready` deltaP `26.7059` edge `0.1153` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8859` n `57` status `ready` deltaP `12.5454` edge `0.2433` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0857` n `57` status `ready` deltaP `7.8172` edge `0.4808` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.705` n `57` status `ready` deltaP `16.2094` edge `0.0588` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6194` n `57` status `ready` deltaP `22.0074` edge `0.0194` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5455` n `57` status `ready` deltaP `12.9425` edge `0.0851` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4795` n `46` status `ready` deltaP `29.7404` edge `0.0286` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6746` n `57` status `ready` deltaP `4.0446` edge `0.1274` maxDD `-2.4297`
- `news_risk_high->metal_1h` score `0.5679` n `30` status `ready` deltaP `13.7824` edge `0.0065` maxDD `-0.0457`
- `market_context_high->commodity_1h` score `0.4716` n `57` status `ready` deltaP `14.5236` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->commodity_1h` score `0.3984` n `30` status `ready` deltaP `8.3832` edge `0.0169` maxDD `-0.0707`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3322` n `57` status `ready` deltaP `2.3989` edge `0.0115` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
