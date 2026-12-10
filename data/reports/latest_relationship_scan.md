# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T04:37:32.983685+00:00`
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

- `news_risk_high->crypto_major_24h` score `82.4919` n `49` status `ready` deltaP `47.3498` edge `6.6703` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.9252` n `49` status `ready` deltaP `43.0556` edge `5.6234` maxDD `0.0`
- `news_risk_high->unknown_24h` score `23.8799` n `49` status `ready` deltaP `3.2986` edge `1.968` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.2065` n `31` status `ready` deltaP `51.9817` edge `1.504` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.1785` n `49` status `ready` deltaP `45.0929` edge `1.3148` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0412` n `49` status `ready` deltaP `31.5735` edge `1.0131` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.6361` n `49` status `ready` deltaP `29.4394` edge `0.7697` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0688` n `31` status `ready` deltaP `30.4928` edge `0.6865` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2978` n `49` status `ready` deltaP `41.3513` edge `0.3814` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0383` n `49` status `ready` deltaP `51.2117` edge `0.176` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8297` n `49` status `ready` deltaP `50.737` edge `0.1518` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1128` n `31` status `ready` deltaP `17.3604` edge `0.339` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3528` n `49` status `ready` deltaP `45.9277` edge `0.0755` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.5617` n `49` status `ready` deltaP `9.9872` edge `0.2753` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4261` n `49` status `ready` deltaP `30.8363` edge `0.0147` maxDD `-0.1146`
- `market_context_high->equity_4h` score `1.8239` n `31` status `ready` deltaP `16.3454` edge `0.0954` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7449` n `31` status `ready` deltaP `22.5414` edge `0.0263` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.7081` n `31` status `ready` deltaP `20.6382` edge `0.023` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5781` n `49` status `ready` deltaP `22.7663` edge `0.0147` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.5341` n `49` status `ready` deltaP `6.5043` edge `0.1808` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
