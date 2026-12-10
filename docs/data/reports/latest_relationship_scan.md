# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T03:07:31.522912+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9295`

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

- `news_risk_high->crypto_major_24h` score `83.594` n `49` status `ready` deltaP `48.3915` edge `6.7552` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `71.6758` n `49` status `ready` deltaP `44.0972` edge `5.679` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.5089` n `31` status `ready` deltaP `51.9817` edge `1.5292` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.6968` n `49` status `ready` deltaP `45.9609` edge `1.3522` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3436` n `49` status `ready` deltaP `31.5735` edge `1.0383` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9967` n `49` status `ready` deltaP `29.8967` edge `0.7967` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.4294` n `31` status `ready` deltaP `30.9501` edge `0.7135` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3158` n `49` status `ready` deltaP `41.3513` edge `0.3829` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1697` n `49` status `ready` deltaP `52.2534` edge `0.18` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9718` n `49` status `ready` deltaP `51.7786` edge `0.1567` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2531` n `31` status `ready` deltaP `18.1089` edge `0.3457` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3408` n `49` status `ready` deltaP `45.9277` edge `0.0745` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.702` n `49` status `ready` deltaP `10.7357` edge `0.282` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3591` n `49` status `ready` deltaP `30.0741` edge `0.0142` maxDD `-0.1146`
- `market_context_high->index_4h` score `1.7009` n `31` status `ready` deltaP `20.6382` edge `0.0224` maxDD `-0.1266`
- `market_context_high->fx_4h` score `1.678` n `31` status `ready` deltaP `21.7792` edge `0.0258` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.6425` n `31` status `ready` deltaP `16.1929` edge `0.0813` maxDD `-1.8569`
- `news_risk_high->crypto_alt_1h` score `1.6396` n `49` status `ready` deltaP `6.9534` edge `0.1866` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5007` n `49` status `ready` deltaP `22.309` edge `0.0113` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3704` n `49` status `ready` deltaP `18.3154` edge `0.0189` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
