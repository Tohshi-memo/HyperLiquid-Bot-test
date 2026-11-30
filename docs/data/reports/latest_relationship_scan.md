# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T01:07:25.477588+00:00`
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

- `market_context_high->equity_24h` score `2.6613` n `67` status `ready` deltaP `15.7702` edge `0.1363` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5416` n `67` status `ready` deltaP `31.7371` edge `0.0388` maxDD `-2.4199`
- `market_context_high->fx_1h` score `0.6346` n `87` status `ready` deltaP `10.9677` edge `0.0019` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.6077` n `67` status `ready` deltaP `14.4227` edge `0.0084` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.5205` n `67` status `ready` deltaP `13.166` edge `0.0083` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0529` n `82` status `ready` deltaP `5.6402` edge `0.0064` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.4456` n `87` status `ready` deltaP `-2.3229` edge `0.0046` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.4561` n `87` status `ready` deltaP `-0.425` edge `0.0002` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.7551` n `87` status `ready` deltaP `-1.4729` edge `-0.0019` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.79` n `67` status `ready` deltaP `4.7341` edge `-0.0281` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.04` n `82` status `ready` deltaP `-1.372` edge `-0.0039` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.3301` n `87` status `ready` deltaP `-1.6174` edge `-0.007` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1175` n `82` status `ready` deltaP `-23.0183` edge `0.0165` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3541` n `82` status `ready` deltaP `-16.9207` edge `-0.0142` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7557` n `82` status `ready` deltaP `-10.5183` edge `-0.0795` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.2691` n `87` status `ready` deltaP `-8.0701` edge `-0.0198` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.3825` n `82` status `ready` deltaP `-5.0305` edge `-0.0512` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.4098` n `87` status `ready` deltaP `-13.2236` edge `-0.1063` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.115` n `82` status `ready` deltaP `-22.4086` edge `-0.3942` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.369` n `67` status `ready` deltaP `-27.8192` edge `-0.4113` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
