# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T01:22:33.039597+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9321`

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

- `news_risk_high->crypto_major_24h` score `84.7004` n `49` status `ready` deltaP `49.6068` edge `6.8393` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `72.2828` n `49` status `ready` deltaP `44.9653` edge `5.7238` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.6829` n `31` status `ready` deltaP `51.9817` edge `1.5437` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.6591` n `49` status `ready` deltaP `46.1345` edge `1.3479` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5176` n `49` status `ready` deltaP `31.5735` edge `1.0528` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `11.1695` n `49` status `ready` deltaP `29.8967` edge `0.8111` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.6022` n `31` status `ready` deltaP `30.9501` edge `0.7279` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.317` n `49` status `ready` deltaP `41.3513` edge `0.383` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1589` n `49` status `ready` deltaP `52.2534` edge `0.1791` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9562` n `49` status `ready` deltaP `51.7786` edge `0.1554` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1787` n `31` status `ready` deltaP `17.8095` edge `0.3415` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3288` n `49` status `ready` deltaP `45.9277` edge `0.0735` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6277` n `49` status `ready` deltaP `10.4363` edge `0.2778` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3493` n `49` status `ready` deltaP `29.9216` edge `0.0144` maxDD `-0.1146`
- `market_context_high->fx_4h` score `1.6682` n `31` status `ready` deltaP `21.6267` edge `0.026` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.5941` n `31` status `ready` deltaP `19.7236` edge `0.0196` maxDD `-0.1266`
- `news_risk_high->crypto_alt_1h` score `1.5833` n `49` status `ready` deltaP `6.654` edge `0.1839` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.38` n `49` status `ready` deltaP `18.4651` edge `0.0187` maxDD `-0.1441`
- `news_risk_high->metal_4h` score `1.3244` n `49` status `ready` deltaP `21.3943` edge `0.0027` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.2732` n `31` status `ready` deltaP `-1.2459` edge `0.1515` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
