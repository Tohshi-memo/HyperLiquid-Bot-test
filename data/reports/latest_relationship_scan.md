# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T19:37:27.195971+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8516`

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

- `market_context_high->unknown_4h` score `6.6355` n `92` status `ready` deltaP `1.7895` edge `0.5477` maxDD `-0.2001`
- `market_context_high->equity_24h` score `3.6337` n `80` status `ready` deltaP `14.8611` edge `0.2234` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5906` n `80` status `ready` deltaP `28.9931` edge `0.0226` maxDD `0.0`
- `market_context_high->index_24h` score `0.8558` n `80` status `ready` deltaP `12.2569` edge `0.0423` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3373` n `97` status `ready` deltaP `10.1102` edge `-0.0001` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.2167` n `80` status `ready` deltaP `8.4028` edge `0.0048` maxDD `-1.7545`
- `market_context_high->metal_1h` score `-0.6813` n `97` status `ready` deltaP `-3.3088` edge `-0.0055` maxDD `-0.7825`
- `market_context_high->metal_4h` score `-0.6835` n `92` status `ready` deltaP `-2.671` edge `0.0038` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6868` n `97` status `ready` deltaP `-4.9725` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6926` n `97` status `ready` deltaP `-4.6731` edge `-0.0045` maxDD `-0.9183`
- `market_context_high->fx_4h` score `-0.9623` n `92` status `ready` deltaP `-0.6893` edge `-0.0088` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.3566` n `80` status `ready` deltaP `1.6667` edge `-0.0803` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3762` n `92` status `ready` deltaP `-4.4804` edge `0.0571` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5926` n `92` status `ready` deltaP `-15.3698` edge `0.0328` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8421` n `92` status `ready` deltaP `-10.1802` edge `0.0065` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1718` n `97` status `ready` deltaP `-7.218` edge `-0.0398` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.5993` n `92` status `ready` deltaP `4.0164` edge `0.1171` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.8662` n `97` status `ready` deltaP `-11.5732` edge `-0.0462` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.6169` n `97` status `ready` deltaP `-14.8975` edge `-0.1124` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.0868` n `92` status `ready` deltaP `-13.4478` edge `-0.276` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
