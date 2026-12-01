# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T11:37:36.928543+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8040`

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

- `market_context_high->unknown_4h` score `28.7966` n `116` status `ready` deltaP `0.8674` edge `2.4006` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.716` n `92` status `ready` deltaP `26.8871` edge `0.0561` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3421` n `116` status `ready` deltaP `10.6804` edge `0.001` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.228` n `116` status `ready` deltaP `6.5496` edge `-0.0019` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.4922` n `92` status `ready` deltaP `3.1023` edge `-0.009` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5516` n `116` status `ready` deltaP `-1.6467` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6135` n `116` status `ready` deltaP `-3.5928` edge `-0.0035` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.7692` n `92` status `ready` deltaP `11.2772` edge `0.0059` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.842` n `116` status `ready` deltaP `9.7456` edge `0.3042` maxDD `-24.836`
- `market_context_high->metal_1h` score `-0.9281` n `116` status `ready` deltaP `-6.6694` edge `-0.0118` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1048` n `116` status `ready` deltaP `-2.2765` edge `-0.0334` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4121` n `116` status `ready` deltaP `-11.1544` edge `0.0279` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.4909` n `116` status `ready` deltaP `-0.5204` edge `0.016` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-1.6566` n `116` status `ready` deltaP `-5.6938` edge `0.0244` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.7653` n `116` status `ready` deltaP `-8.074` edge `0.0023` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.249` n `116` status `ready` deltaP `-9.9927` edge `-0.0276` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7588` n `116` status `ready` deltaP `-8.2852` edge `-0.0421` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.6864` n `92` status `ready` deltaP `-8.3635` edge `-0.2354` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-3.8462` n `92` status `ready` deltaP `5.7065` edge `-0.3389` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.6864` n `116` status `ready` deltaP `-3.0908` edge `-0.0373` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
