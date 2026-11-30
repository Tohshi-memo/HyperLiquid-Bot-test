# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T01:22:23.362071+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8240`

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

- `market_context_high->equity_24h` score `2.7549` n `67` status `ready` deltaP `15.7702` edge `0.1441` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5248` n `67` status `ready` deltaP `31.7371` edge `0.0374` maxDD `-2.4199`
- `market_context_high->fx_24h` score `0.5963` n `67` status `ready` deltaP `14.2491` edge `0.0081` maxDD `-0.4649`
- `market_context_high->fx_1h` score `0.5922` n `88` status `ready` deltaP `10.4382` edge `0.0019` maxDD `-0.1042`
- `market_context_high->index_24h` score `0.5289` n `67` status `ready` deltaP `13.166` edge `0.009` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0541` n `82` status `ready` deltaP `5.6402` edge `0.0065` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.4309` n `88` status `ready` deltaP `0.0` edge `0.0006` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.4718` n `88` status `ready` deltaP `-2.7218` edge `0.0039` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.7043` n `88` status `ready` deltaP `-0.8982` edge `-0.0015` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.7869` n `67` status `ready` deltaP `4.7341` edge `-0.0277` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.0546` n `82` status `ready` deltaP `-1.5244` edge `-0.0041` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2285` n `88` status `ready` deltaP `-1.0819` edge `-0.0021` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.0785` n `88` status `ready` deltaP `-7.5667` edge `-0.0172` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.1072` n `82` status `ready` deltaP `-22.8659` edge `0.0168` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3636` n `82` status `ready` deltaP `-17.0731` edge `-0.0144` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7604` n `82` status `ready` deltaP `-10.5183` edge `-0.0801` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.384` n `82` status `ready` deltaP `-5.0305` edge `-0.0514` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3216` n `88` status `ready` deltaP `-12.6157` edge `-0.103` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.1114` n `82` status `ready` deltaP `-22.4086` edge `-0.3939` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3714` n `67` status `ready` deltaP `-27.8192` edge `-0.4115` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
