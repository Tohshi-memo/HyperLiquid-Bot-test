# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T14:52:28.948556+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6771`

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

- `market_context_high->unknown_4h` score `268.1747` n `116` status `ready` deltaP `1.6296` edge `22.3437` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6115` n `116` status `ready` deltaP `37.7455` edge `0.225` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.0153` n `116` status `ready` deltaP `15.6011` edge `1.4281` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.2743` n `116` status `ready` deltaP `10.1413` edge `0.2249` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.4759` n `116` status `ready` deltaP `15.9956` edge `0.5597` maxDD `-24.836`
- `market_context_high->index_24h` score `0.7783` n `116` status `ready` deltaP `11.183` edge `0.043` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4784` n `116` status `ready` deltaP `13.0756` edge `0.0025` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0504` n `116` status `ready` deltaP `20.7855` edge `0.0476` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.0121` n `116` status `ready` deltaP `10.0557` edge `0.0024` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2978` n `116` status `ready` deltaP `2.5449` edge `0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6586` n `116` status `ready` deltaP `-4.6407` edge `-0.0023` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8344` n `116` status `ready` deltaP `0.893` edge `0.0859` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8776` n `116` status `ready` deltaP `-2.4653` edge `0.0385` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.946` n `116` status `ready` deltaP `-6.8191` edge `-0.0131` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1358` n `116` status `ready` deltaP `-3.7373` edge `-0.0279` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.4526` n `116` status `ready` deltaP `-3.4167` edge `0.0397` maxDD `-6.9193`
- `market_context_high->index_4h` score `-2.0118` n `116` status `ready` deltaP `-13.7142` edge `0.0083` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2414` n `116` status `ready` deltaP `-5.4409` edge `0.0044` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6628` n `116` status `ready` deltaP `-15.4805` edge `-0.0255` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.7879` n `116` status `ready` deltaP `1.6583` edge `-0.1435` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
