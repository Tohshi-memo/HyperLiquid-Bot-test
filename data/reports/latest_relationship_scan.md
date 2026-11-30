# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T01:52:24.318254+00:00`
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

- `market_context_high->equity_24h` score `2.9637` n `67` status `ready` deltaP `15.7702` edge `0.1615` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.4828` n `67` status `ready` deltaP `31.7371` edge `0.0339` maxDD `-2.4199`
- `market_context_high->fx_1h` score `0.5892` n `90` status `ready` deltaP `10.3859` edge `0.002` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.5728` n `67` status `ready` deltaP `13.9019` edge `0.0074` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.5493` n `67` status `ready` deltaP `13.166` edge `0.0107` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0553` n `82` status `ready` deltaP `5.6402` edge `0.0066` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3934` n `90` status `ready` deltaP `0.8117` edge `0.0` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.4168` n `90` status `ready` deltaP `-1.8596` edge `0.0052` maxDD `-0.366`
- `market_context_high->metal_24h` score `-0.7752` n `67` status `ready` deltaP `4.7341` edge `-0.0262` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.8016` n `90` status `ready` deltaP `-2.0093` edge `-0.0022` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-1.0558` n `82` status `ready` deltaP `-1.5244` edge `-0.0042` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.4518` n `90` status `ready` deltaP `-2.2688` edge `-0.0128` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.0882` n `82` status `ready` deltaP `-22.561` edge `0.0172` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3818` n `82` status `ready` deltaP `-17.378` edge `-0.0147` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.751` n `82` status `ready` deltaP `-10.5183` edge `-0.0789` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.4076` n `90` status `ready` deltaP `-8.5263` edge `-0.0283` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.3762` n `82` status `ready` deltaP `-5.0305` edge `-0.0504` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.4026` n `90` status `ready` deltaP `-13.3733` edge `-0.1047` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.0946` n `82` status `ready` deltaP `-22.4086` edge `-0.3925` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3342` n `67` status `ready` deltaP `-27.8192` edge `-0.4084` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
