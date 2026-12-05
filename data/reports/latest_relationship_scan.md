# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T05:22:24.682583+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6604`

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

- `market_context_high->unknown_4h` score `526.4814` n `93` status `ready` deltaP `2.5832` edge `43.8629` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `18.3942` n `93` status `ready` deltaP `28.9931` edge `2.6782` maxDD `-30.7271`
- `market_context_high->equity_24h` score `13.0017` n `93` status `ready` deltaP `22.6086` edge `0.9524` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `8.0338` n `93` status `ready` deltaP `28.7012` edge `1.0714` maxDD `-11.9548`
- `market_context_high->commodity_24h` score `6.4704` n `93` status `ready` deltaP `41.4371` edge `0.3553` maxDD `-3.3879`
- `market_context_high->crypto_alt_24h` score `5.0664` n `93` status `ready` deltaP `23.9975` edge `1.613` maxDD `-78.2094`
- `market_context_high->index_24h` score `3.6809` n `93` status `ready` deltaP `26.7361` edge `0.1285` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `2.9943` n `93` status `ready` deltaP `14.916` edge `0.7266` maxDD `-24.039`
- `market_context_high->fx_1h` score `0.6378` n `93` status `ready` deltaP `11.9841` edge `0.0016` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.5042` n `93` status `ready` deltaP `5.3007` edge `0.1822` maxDD `-9.5656`
- `market_context_high->equity_4h` score `0.4384` n `93` status `ready` deltaP `7.0385` edge `0.1791` maxDD `-4.2518`
- `market_context_high->crypto_alt_1h` score `-0.089` n `93` status `ready` deltaP `0.8499` edge `0.1405` maxDD `-8.9397`
- `market_context_high->commodity_1h` score `-0.196` n `93` status `ready` deltaP `4.4572` edge `0.0013` maxDD `-1.1581`
- `market_context_high->commodity_4h` score `-0.2545` n `93` status `ready` deltaP `1.0654` edge `0.0521` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.2882` n `93` status `ready` deltaP `7.2614` edge `-0.0019` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.432` n `93` status `ready` deltaP `-1.6805` edge `0.0011` maxDD `-0.2889`
- `market_context_high->fx_24h` score `-0.4674` n `93` status `ready` deltaP `15.3225` edge `0.0386` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7168` n `93` status `ready` deltaP `-0.9996` edge `-0.0002` maxDD `-3.1358`
- `market_context_high->index_4h` score `-0.8041` n `93` status `ready` deltaP `-4.9338` edge `0.0264` maxDD `-0.3944`
- `market_context_high->metal_1h` score `-1.5017` n `93` status `ready` deltaP `-7.2339` edge `-0.0144` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
