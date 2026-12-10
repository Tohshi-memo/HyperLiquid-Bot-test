# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T21:37:28.875879+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10738`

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

- `market_context_high->unknown_24h` score `847.2834` n `31` status `ready` deltaP `3.2929` edge `70.585` maxDD `0.0`
- `news_risk_high->unknown_24h` score `169.9938` n `49` status `ready` deltaP `3.2929` edge `14.1442` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0542` n `49` status `ready` deltaP `45.0041` edge `6.4828` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `66.8931` n `49` status `ready` deltaP `37.6083` edge `5.3237` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8387` n `31` status `ready` deltaP `45.7539` edge `2.0982` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.1915` n `31` status `ready` deltaP `34.3825` edge `2.1271` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `27.3628` n `31` status `ready` deltaP `2.8718` edge `2.2716` maxDD `-0.5073`
- `market_context_high->crypto_major_4h` score `22.8013` n `31` status `ready` deltaP `54.4207` edge `1.5373` maxDD `0.0`
- `news_risk_high->unknown_1h` score `22.5032` n `49` status `ready` deltaP `2.166` edge `1.8762` maxDD `-0.5632`
- `market_context_high->crypto_major_24h` score `18.0701` n `31` status `ready` deltaP `15.6426` edge `1.6482` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.6` n `49` status `ready` deltaP `39.6315` edge `1.053` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6359` n `49` status `ready` deltaP `34.0125` edge `1.0464` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9472` n `49` status `ready` deltaP `30.6589` edge `0.7875` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3799` n `31` status `ready` deltaP `31.7123` edge `0.7043` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.9506` n `49` status `ready` deltaP `35.3412` edge `0.3092` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.6736` n `49` status `ready` deltaP `50.6455` edge `0.1394` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.184` n `49` status `ready` deltaP `44.523` edge `0.1494` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0469` n `31` status `ready` deltaP `16.6119` edge `0.3385` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0044` n `49` status `ready` deltaP `43.7936` edge `0.0607` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.3198` n `31` status `ready` deltaP `18.7844` edge `0.2038` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
