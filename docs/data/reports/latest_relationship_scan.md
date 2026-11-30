# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T00:37:30.312940+00:00`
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

- `market_context_high->commodity_24h` score `2.5728` n `67` status `ready` deltaP `31.7371` edge `0.0414` maxDD `-2.4199`
- `market_context_high->equity_24h` score `2.5209` n `67` status `ready` deltaP `15.7702` edge `0.1246` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.6362` n `85` status `ready` deltaP `11.0479` edge `0.0015` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.6304` n `67` status `ready` deltaP `14.7699` edge `0.009` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.5085` n `67` status `ready` deltaP `13.166` edge `0.0073` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0359` n `82` status `ready` deltaP `5.4878` edge `0.006` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3927` n `85` status `ready` deltaP `-1.4864` edge `0.0058` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.4065` n `85` status `ready` deltaP `0.4385` edge `0.0008` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.8009` n `67` status `ready` deltaP `4.7341` edge `-0.0295` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.8539` n `85` status `ready` deltaP `-2.5132` edge `-0.0032` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-0.9901` n `85` status `ready` deltaP `-2.4269` edge `-0.0177` maxDD `-3.7783`
- `market_context_high->metal_4h` score `-1.0388` n `82` status `ready` deltaP `-1.372` edge `-0.0038` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-2.1403` n `82` status `ready` deltaP `-23.3232` edge `0.0156` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3343` n `82` status `ready` deltaP `-16.6158` edge `-0.0137` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.751` n `82` status `ready` deltaP `-10.5183` edge `-0.0789` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.2784` n `85` status `ready` deltaP `-8.0962` edge `-0.0204` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.3974` n `82` status `ready` deltaP `-5.1829` edge `-0.0521` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3639` n `85` status `ready` deltaP `-12.4393` edge `-0.1077` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.1682` n `82` status `ready` deltaP `-22.7134` edge `-0.3966` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.339` n `67` status `ready` deltaP `-27.8192` edge `-0.4088` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
