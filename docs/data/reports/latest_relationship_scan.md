# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T02:07:26.687463+00:00`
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

- `market_context_high->equity_24h` score `3.0585` n `67` status `ready` deltaP `15.7702` edge `0.1694` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.4588` n `67` status `ready` deltaP `31.7371` edge `0.0319` maxDD `-2.4199`
- `market_context_high->fx_24h` score `0.5705` n `67` status `ready` deltaP `13.9019` edge `0.0071` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.5577` n `67` status `ready` deltaP `13.166` edge `0.0114` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.547` n `91` status `ready` deltaP `9.8885` edge `0.0018` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0687` n `82` status `ready` deltaP `5.7926` edge `0.0067` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3814` n `91` status `ready` deltaP `-1.4477` edge `0.007` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.435` n `91` status `ready` deltaP `0.2501` edge `-0.0016` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.7689` n `67` status `ready` deltaP `4.7341` edge `-0.0254` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.853` n `91` status `ready` deltaP `-2.5466` edge `-0.0029` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-1.0546` n `82` status `ready` deltaP `-1.5244` edge `-0.0041` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.6238` n `91` status `ready` deltaP `-2.8426` edge `-0.0233` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.0795` n `82` status `ready` deltaP `-22.4086` edge `0.0173` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3905` n `82` status `ready` deltaP `-17.5304` edge `-0.0148` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7424` n `82` status `ready` deltaP `-10.5183` edge `-0.0778` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.5047` n `91` status `ready` deltaP `-8.9903` edge `-0.0333` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.3661` n `82` status `ready` deltaP `-5.0305` edge `-0.0491` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.4607` n `91` status `ready` deltaP `-13.7396` edge `-0.1071` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.0778` n `82` status `ready` deltaP `-22.4086` edge `-0.3911` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3162` n `67` status `ready` deltaP `-27.8192` edge `-0.4069` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
