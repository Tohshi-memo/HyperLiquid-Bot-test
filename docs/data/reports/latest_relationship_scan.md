# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T22:22:27.069852+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8868`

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

- `market_context_high->commodity_24h` score `2.7492` n `67` status `ready` deltaP `31.7371` edge `0.0561` maxDD `-2.4199`
- `market_context_high->equity_24h` score `1.6437` n `67` status `ready` deltaP `15.7702` edge `0.0515` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.7366` n `67` status `ready` deltaP `16.3324` edge `0.0122` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4281` n `67` status `ready` deltaP `13.166` edge `0.0006` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3296` n `82` status `ready` deltaP `9.5845` edge `0.0005` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0203` n `82` status `ready` deltaP `5.4878` edge `0.0047` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3575` n `82` status `ready` deltaP `-1.0479` edge `0.0074` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.3784` n `82` status `ready` deltaP `1.0698` edge `0.0002` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6917` n `82` status `ready` deltaP `-4.7064` edge `-0.0061` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8587` n `67` status `ready` deltaP `4.3869` edge `-0.0346` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9974` n `82` status `ready` deltaP `-0.9146` edge `-0.0034` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.273` n `82` status `ready` deltaP `-4.491` edge `-0.0402` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1752` n `82` status `ready` deltaP `-23.933` edge `0.0152` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3628` n `82` status `ready` deltaP `-17.0731` edge `-0.0143` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8892` n `82` status `ready` deltaP `-11.5854` edge `-0.0895` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.9751` n `82` status `ready` deltaP `-10.2052` edge `-0.0644` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.5899` n `82` status `ready` deltaP `-5.9451` edge `-0.0717` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-6.0475` n `82` status `ready` deltaP `-14.9993` edge `-0.1476` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.4644` n `82` status `ready` deltaP `-23.4756` edge `-0.4162` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.4834` n `67` status `ready` deltaP `-28.5137` edge `-0.4162` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
