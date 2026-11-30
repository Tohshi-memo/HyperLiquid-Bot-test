# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T01:37:23.207378+00:00`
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

- `market_context_high->equity_24h` score `2.8701` n `67` status `ready` deltaP `15.7702` edge `0.1537` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5044` n `67` status `ready` deltaP `31.7371` edge `0.0357` maxDD `-2.4199`
- `market_context_high->fx_1h` score `0.6326` n `89` status `ready` deltaP `10.8979` edge `0.0022` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.5842` n `67` status `ready` deltaP `14.0755` edge `0.0077` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.5409` n `67` status `ready` deltaP `13.166` edge `0.01` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0541` n `82` status `ready` deltaP `5.6402` edge `0.0065` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.4126` n `89` status `ready` deltaP `0.4121` edge `0.0002` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.449` n `89` status `ready` deltaP `-2.2842` edge `0.0039` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.7516` n `89` status `ready` deltaP `-1.46` edge `-0.0017` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.7814` n `67` status `ready` deltaP `4.7341` edge `-0.027` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.057` n `82` status `ready` deltaP `-1.5244` edge `-0.0043` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.3437` n `89` status `ready` deltaP `-1.682` edge `-0.0077` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.0969` n `82` status `ready` deltaP `-22.7135` edge `0.0171` maxDD `-1.0946`
- `market_context_high->crypto_major_1h` score `-2.1583` n `89` status `ready` deltaP `-8.0519` edge `-0.0242` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.3723` n `82` status `ready` deltaP `-17.2256` edge `-0.0145` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7534` n `82` status `ready` deltaP `-10.5183` edge `-0.0792` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.3793` n `82` status `ready` deltaP `-5.0305` edge `-0.0508` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3714` n `89` status `ready` deltaP `-12.9987` edge `-0.1046` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.1018` n `82` status `ready` deltaP `-22.4086` edge `-0.3931` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3498` n `67` status `ready` deltaP `-27.8192` edge `-0.4097` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
