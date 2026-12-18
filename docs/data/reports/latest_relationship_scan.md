# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T07:52:39.066039+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6065`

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

- `news_risk_high->unknown_4h` score `966.5046` n `39` status `ready` deltaP `5.8748` edge `80.5101` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `539.5722` n `31` status `ready` deltaP `3.4722` edge `44.9412` maxDD `0.0`
- `news_risk_high->unknown_24h` score `490.6131` n `39` status `ready` deltaP `-4.2201` edge `40.9223` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `255.0004` n `36` status `ready` deltaP `4.2914` edge `21.2406` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `40.4634` n `39` status `ready` deltaP `8.1376` edge `3.3348` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5163` n `31` status `ready` deltaP `19.5788` edge `0.7285` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.0427` n `31` status `ready` deltaP `16.9746` edge `0.552` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.1911` n `31` status `ready` deltaP `35.4615` edge `0.206` maxDD `-0.1186`
- `market_context_high->metal_24h` score `2.9596` n `31` status `ready` deltaP `23.7008` edge `0.1304` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.796` n `36` status `ready` deltaP `28.8257` edge `0.0619` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6898` n `31` status `ready` deltaP `18.246` edge `0.1877` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3872` n `31` status `ready` deltaP `27.5202` edge `0.04` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4695` n `36` status `ready` deltaP `11.416` edge `0.0785` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.419` n `36` status `ready` deltaP `16.3673` edge `0.0309` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1648` n `39` status `ready` deltaP `18.1364` edge `0.0103` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1461` n `39` status `ready` deltaP `18.4686` edge `0.007` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0245` n `39` status `ready` deltaP `22.062` edge `0.0105` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.2817` n `36` status `ready` deltaP `-8.7568` edge `0.1681` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.267` n `39` status `ready` deltaP `8.8247` edge `0.0011` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1008` n `39` status `ready` deltaP `6.7152` edge `0.0013` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
