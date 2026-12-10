# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T04:22:25.105476+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9460`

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

- `news_risk_high->crypto_major_24h` score `82.6834` n `49` status `ready` deltaP `47.5234` edge `6.6851` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `71.0591` n `49` status `ready` deltaP `43.2292` edge `5.6334` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.2629` n `31` status `ready` deltaP `51.9817` edge `1.5087` maxDD `0.0`
- `news_risk_high->unknown_24h` score `19.4243` n `49` status `ready` deltaP `3.2986` edge `1.5967` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.2812` n `49` status `ready` deltaP `45.2665` edge `1.3222` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0976` n `49` status `ready` deltaP `31.5735` edge `1.0178` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7083` n `49` status `ready` deltaP `29.5918` edge `0.7747` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.141` n `31` status `ready` deltaP `30.6452` edge `0.6915` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3014` n `49` status `ready` deltaP `41.3513` edge `0.3817` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0618` n `49` status `ready` deltaP `51.3853` edge `0.1768` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8532` n `49` status `ready` deltaP `50.9106` edge `0.1526` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1572` n `31` status `ready` deltaP `17.5101` edge `0.3417` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3516` n `49` status `ready` deltaP `45.9277` edge `0.0754` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6061` n `49` status `ready` deltaP `10.1369` edge `0.278` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4261` n `49` status `ready` deltaP `30.8363` edge `0.0147` maxDD `-0.1146`
- `market_context_high->equity_4h` score `1.8011` n `31` status `ready` deltaP `16.3454` edge `0.0935` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7449` n `31` status `ready` deltaP `22.5414` edge `0.0263` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.7069` n `31` status `ready` deltaP `20.6382` edge `0.0229` maxDD `-0.1266`
- `news_risk_high->crypto_alt_1h` score `1.5749` n `49` status `ready` deltaP `6.654` edge `0.1832` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5721` n `49` status `ready` deltaP `22.7663` edge `0.0142` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
