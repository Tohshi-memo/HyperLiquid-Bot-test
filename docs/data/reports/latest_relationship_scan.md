# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T21:37:38.160032+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9168`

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

- `market_context_high->unknown_24h` score `487.7579` n `31` status `ready` deltaP `2.0833` edge `40.6326` maxDD `0.0`
- `market_context_high->unknown_4h` score `350.5567` n `33` status `ready` deltaP `1.3904` edge `29.2143` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `62.6834` n `49` status `ready` deltaP `44.9193` edge `5.0358` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `47.9213` n `49` status `ready` deltaP `37.3264` edge `3.7446` maxDD `0.0`
- `market_context_high->equity_24h` score `29.6657` n `31` status `ready` deltaP `44.2708` edge `2.177` maxDD `0.0`
- `news_risk_high->unknown_1h` score `18.0215` n `49` status `ready` deltaP `0.5193` edge `1.5137` maxDD `-0.5632`
- `market_context_high->crypto_major_4h` score `17.2555` n `33` status `ready` deltaP `44.7016` edge `1.1677` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.427` n `49` status `ready` deltaP `38.1484` edge `1.1318` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.4176` n `49` status `ready` deltaP `30.354` edge `0.8026` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `9.2197` n `31` status `ready` deltaP `34.1006` edge `0.548` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.1448` n `49` status `ready` deltaP `62.7161` edge `0.3482` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `7.3629` n `49` status `ready` deltaP `27.0003` edge `0.5132` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.0766` n `49` status `ready` deltaP `33.8861` edge `0.3294` maxDD `-0.5806`
- `market_context_high->crypto_alt_4h` score `5.5274` n `33` status `ready` deltaP `23.1661` edge `0.3569` maxDD `-2.0577`
- `news_risk_high->index_24h` score `5.2091` n `49` status `ready` deltaP `41.8367` edge `0.1694` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2424` n `49` status `ready` deltaP `45.0131` edge `0.0724` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.602` n `33` status `ready` deltaP `11.5043` edge `0.2537` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.2251` n `31` status `ready` deltaP `24.1935` edge `0.1462` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.6689` n `31` status `ready` deltaP `13.144` edge `0.1818` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.6059` n `49` status `ready` deltaP `32.5131` edge `0.0185` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
