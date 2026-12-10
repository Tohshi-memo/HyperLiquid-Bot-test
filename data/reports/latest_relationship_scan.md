# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T07:52:24.936087+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10149`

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

- `news_risk_high->unknown_24h` score `84.4859` n `49` status `ready` deltaP `3.2986` edge `7.0185` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.7093` n `49` status `ready` deltaP `45.0929` edge `6.5368` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.5855` n `49` status `ready` deltaP `40.7986` edge `5.5268` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.3162` n `31` status `ready` deltaP `51.0671` edge `1.4359` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.8148` n `49` status `ready` deltaP `42.8359` edge `1.2162` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.1508` n `49` status `ready` deltaP `30.6589` edge `0.945` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.6339` n `49` status `ready` deltaP `27.4577` edge `0.6994` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.0666` n `31` status `ready` deltaP `28.5111` edge `0.6162` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2654` n `49` status `ready` deltaP `41.3513` edge `0.3787` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7306` n `49` status `ready` deltaP `48.9548` edge `0.1654` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.4621` n `49` status `ready` deltaP `48.8273` edge `0.1339` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8213` n `31` status `ready` deltaP `16.6119` edge `0.3197` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2922` n `49` status `ready` deltaP `45.4704` edge `0.0735` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3737` n `49` status `ready` deltaP `30.2265` edge `0.0144` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2703` n `49` status `ready` deltaP `9.2387` edge `0.256` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.6926` n `31` status `ready` deltaP `21.9316` edge `0.026` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.6009` n `31` status `ready` deltaP `15.5832` edge `0.0819` maxDD `-1.8569`
- `news_risk_high->metal_4h` score `1.5903` n `49` status `ready` deltaP `22.9187` edge `0.0147` maxDD `-0.1305`
- `market_context_high->index_4h` score `1.5903` n `31` status `ready` deltaP `19.5712` edge `0.0203` maxDD `-0.1266`
- `news_risk_high->commodity_1h` score `1.3465` n `49` status `ready` deltaP `18.016` edge `0.0189` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
