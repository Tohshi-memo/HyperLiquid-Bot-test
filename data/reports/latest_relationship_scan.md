# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T14:22:32.418514+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10655`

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

- `market_context_high->unknown_24h` score `856.0595` n `31` status `ready` deltaP `3.2986` edge `71.3163` maxDD `0.0`
- `news_risk_high->unknown_24h` score `178.7699` n `49` status `ready` deltaP `3.2986` edge `14.8755` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.645` n `49` status `ready` deltaP `44.9193` edge `6.5326` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8248` n `49` status `ready` deltaP `38.7153` edge `5.4773` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1233` n `31` status `ready` deltaP `35.4895` edge `2.2807` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.3978` n `31` status `ready` deltaP `46.0069` edge `2.1431` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0955` n `31` status `ready` deltaP `52.439` edge `1.4917` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6609` n `31` status `ready` deltaP `15.5578` edge `1.698` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.1591` n `49` status `ready` deltaP `39.8845` edge `1.0979` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9302` n `49` status `ready` deltaP `32.0308` edge `1.0008` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.5413` n `49` status `ready` deltaP `28.5247` edge `0.7679` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.974` n `31` status `ready` deltaP `29.5781` edge `0.6847` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `7.1732` n `49` status `ready` deltaP `1.8666` edge `0.6007` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `6.8915` n `49` status `ready` deltaP `39.9625` edge `0.3568` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2533` n `49` status `ready` deltaP `44.7881` edge `0.1534` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0085` n `49` status `ready` deltaP `47.612` edge `0.1042` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.723` n `31` status `ready` deltaP `16.0131` edge `0.3155` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1666` n `49` status `ready` deltaP `44.8606` edge `0.0671` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2692` n `31` status `ready` deltaP `27.1449` edge `0.1302` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3749` n `49` status `ready` deltaP `30.2265` edge `0.0145` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
