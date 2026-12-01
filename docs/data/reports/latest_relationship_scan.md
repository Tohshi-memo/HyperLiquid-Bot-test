# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T10:07:28.274797+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8036`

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

- `market_context_high->unknown_4h` score `23.7914` n `116` status `ready` deltaP `0.8674` edge `1.9835` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.569` n `92` status `ready` deltaP `25.8454` edge `0.0508` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3265` n `116` status `ready` deltaP `10.381` edge `0.001` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2272` n `116` status `ready` deltaP `6.5496` edge `-0.0018` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.3333` n `92` status `ready` deltaP `4.144` edge `-0.0027` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5524` n `116` status `ready` deltaP `-1.6467` edge `-0.0037` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5847` n `116` status `ready` deltaP `-3.1437` edge `-0.0028` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.7236` n `116` status `ready` deltaP `10.5078` edge `0.3143` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.7594` n `92` status `ready` deltaP `11.4508` edge `0.006` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9273` n `116` status `ready` deltaP `-6.6694` edge `-0.0117` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0307` n `116` status `ready` deltaP `-1.8274` edge `-0.0269` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.3031` n `116` status `ready` deltaP `0.2418` edge `0.035` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.4909` n `116` status `ready` deltaP `-12.069` edge `0.0239` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6395` n `116` status `ready` deltaP `-5.3944` edge `0.0246` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.7132` n `116` status `ready` deltaP `-7.3118` edge `0.0039` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.1994` n `116` status `ready` deltaP `-9.6878` edge `-0.0255` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7245` n `116` status `ready` deltaP `-7.9858` edge `-0.0397` maxDD `-16.8423`
- `market_context_high->equity_24h` score `-2.8641` n `92` status `ready` deltaP `6.7482` edge `-0.264` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-3.5656` n `92` status `ready` deltaP `-7.4955` edge `-0.2257` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.5468` n `116` status `ready` deltaP `-2.1762` edge `-0.0255` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
