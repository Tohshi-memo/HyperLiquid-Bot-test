# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T05:52:29.353649+00:00`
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

- `news_risk_high->crypto_major_24h` score `81.6388` n `49` status `ready` deltaP `46.4818` edge `6.605` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.3026` n `49` status `ready` deltaP `42.1875` edge `5.5773` maxDD `0.0`
- `news_risk_high->unknown_24h` score `53.4563` n `49` status `ready` deltaP `3.2986` edge `4.4327` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8979` n `31` status `ready` deltaP `51.8293` edge `1.4793` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.6627` n `49` status `ready` deltaP `44.2248` edge `1.2776` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.7326` n `49` status `ready` deltaP `31.4211` edge `0.9884` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.2427` n `49` status `ready` deltaP `28.6772` edge `0.742` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.6754` n `31` status `ready` deltaP `29.7306` edge `0.6588` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2774` n `49` status `ready` deltaP `41.3513` edge `0.3797` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.9221` n `49` status `ready` deltaP `50.3436` edge `0.1721` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.693` n `49` status `ready` deltaP `49.8689` edge `0.1462` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.94` n `31` status `ready` deltaP `17.061` edge `0.3266` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3042` n `49` status `ready` deltaP `45.4704` edge `0.0745` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.4261` n `49` status `ready` deltaP `30.8363` edge `0.0147` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.389` n `49` status `ready` deltaP `9.6878` edge `0.2629` maxDD `-8.2723`
- `market_context_high->equity_4h` score `1.7913` n `31` status `ready` deltaP `16.1929` edge `0.0937` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7449` n `31` status `ready` deltaP `22.5414` edge `0.0263` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.6729` n `31` status `ready` deltaP `20.3334` edge `0.0221` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5393` n `49` status `ready` deltaP `22.4614` edge `0.0135` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.323` n `49` status `ready` deltaP `5.9055` edge `0.1672` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
