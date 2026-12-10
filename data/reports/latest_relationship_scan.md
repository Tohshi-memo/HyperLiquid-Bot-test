# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T12:07:41.306601+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10361`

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

- `market_context_high->unknown_24h` score `837.8795` n `31` status `ready` deltaP `3.2986` edge `69.8013` maxDD `0.0`
- `news_risk_high->unknown_24h` score `160.5899` n `49` status `ready` deltaP `3.2986` edge `13.3605` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0006` n `49` status `ready` deltaP `43.704` edge `6.487` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8178` n `49` status `ready` deltaP `39.0625` edge `5.4744` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1162` n `31` status `ready` deltaP `35.8367` edge `2.2778` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.618` n `31` status `ready` deltaP `46.1806` edge `2.1603` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.4785` n `31` status `ready` deltaP `52.2866` edge `1.4413` maxDD `0.0`
- `news_risk_high->unknown_1h` score `18.3693` n `49` status `ready` deltaP `1.5672` edge `1.5357` maxDD `-0.5632`
- `market_context_high->crypto_major_24h` score `18.0165` n `31` status `ready` deltaP `14.3425` edge `1.6524` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.3794` n `49` status `ready` deltaP `40.0582` edge `1.1151` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.3132` n `49` status `ready` deltaP `31.8784` edge `0.9504` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.0947` n `49` status `ready` deltaP `28.3723` edge `0.7317` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.5274` n `31` status `ready` deltaP `29.4257` edge `0.6485` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1538` n `49` status `ready` deltaP `41.3513` edge `0.3694` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3745` n `49` status `ready` deltaP `46.0034` edge `0.1554` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1828` n `49` status `ready` deltaP `48.3064` edge `0.1141` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.4543` n `31` status `ready` deltaP `15.564` edge `0.2961` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2062` n `49` status `ready` deltaP `44.8606` edge `0.0704` maxDD `-0.183`
- `market_context_high->index_24h` score `3.3904` n `31` status `ready` deltaP `28.3602` edge `0.1322` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3359` n `49` status `ready` deltaP `29.7692` edge `0.0143` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
