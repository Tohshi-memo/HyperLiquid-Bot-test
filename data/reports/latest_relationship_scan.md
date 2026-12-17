# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T18:22:28.720417+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9041`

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

- `market_context_high->unknown_24h` score `961.761` n `33` status `ready` deltaP `3.4722` edge `80.1236` maxDD `0.0`
- `news_risk_high->unknown_4h` score `875.139` n `39` status `ready` deltaP `5.8748` edge `72.8963` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.2791` n `39` status `ready` deltaP `-4.2201` edge `54.9778` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `222.3819` n `38` status `ready` deltaP `-2.2224` edge `18.5961` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `186.0597` n `38` status `ready` deltaP `5.468` edge `15.4877` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `13.5319` n `33` status `ready` deltaP `23.769` edge `1.0352` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `10.4263` n `33` status `ready` deltaP `21.8592` edge `0.8014` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.3341` n `33` status `ready` deltaP `20.2652` edge `0.3946` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.5218` n `33` status `ready` deltaP `35.8902` edge `0.2473` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.3981` n `33` status `ready` deltaP `24.3529` edge `0.1626` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.7582` n `33` status `ready` deltaP `28.6932` edge `0.0631` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.2947` n `39` status `ready` deltaP `27.9648` edge `0.134` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.2709` n `38` status `ready` deltaP `25.4806` edge `0.0424` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.335` n `38` status `ready` deltaP `16.0022` edge `0.027` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1315` n `39` status `ready` deltaP `18.3162` edge `0.0068` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.9648` n `39` status `ready` deltaP `16.612` edge `0.0038` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9279` n `38` status `ready` deltaP `12.0106` edge `0.0792` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.4792` n `39` status `ready` deltaP `10.5262` edge `0.0244` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1907` n `39` status `ready` deltaP `7.4774` edge `0.0003` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0247` n `38` status `ready` deltaP `6.9801` edge `-0.0028` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
