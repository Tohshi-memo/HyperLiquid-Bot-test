# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T18:07:29.691248+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `459.975` n `31` status `ready` deltaP `2.2569` edge `38.3162` maxDD `0.0`
- `market_context_high->unknown_4h` score `347.8537` n `33` status `ready` deltaP `1.8477` edge `28.986` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `64.9106` n `49` status `ready` deltaP `44.9193` edge `5.2214` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `50.4408` n `49` status `ready` deltaP `37.5` edge `3.9534` maxDD `0.0`
- `market_context_high->equity_24h` score `30.216` n `31` status `ready` deltaP `45.6597` edge `2.2136` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.1406` n `33` status `ready` deltaP `46.5309` edge `1.3126` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.9773` n `49` status `ready` deltaP `39.5373` edge `1.1684` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.3028` n `49` status `ready` deltaP `32.1833` edge `0.9475` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.7929` n `49` status `ready` deltaP `1.4175` edge `1.072` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `11.7392` n `31` status `ready` deltaP `34.2742` edge `0.7568` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `9.4253` n `49` status `ready` deltaP `28.5247` edge `0.6749` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.278` n `49` status `ready` deltaP `63.9314` edge `0.3512` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.5898` n `33` status `ready` deltaP `24.6905` edge `0.5186` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.7178` n `49` status `ready` deltaP `33.8861` edge `0.2995` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4528` n `49` status `ready` deltaP `44.2673` edge `0.1735` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2922` n `49` status `ready` deltaP `45.4704` edge `0.0735` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7832` n `33` status `ready` deltaP `11.9534` edge `0.2658` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4687` n `31` status `ready` deltaP `26.6241` edge `0.1503` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `2.9265` n `31` status `ready` deltaP `15.5578` edge `0.3868` maxDD `-16.7312`
- `market_context_high->metal_24h` score `2.8021` n `31` status `ready` deltaP `14.3593` edge `0.1848` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
