# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T04:52:23.010145+00:00`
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

- `news_risk_high->crypto_major_24h` score `82.3112` n `49` status `ready` deltaP `47.1762` edge `6.6564` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.7986` n `49` status `ready` deltaP `42.8819` edge `5.614` maxDD `0.0`
- `news_risk_high->unknown_24h` score `29.3735` n `49` status `ready` deltaP `3.2986` edge `2.4258` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.1441` n `31` status `ready` deltaP `51.9817` edge `1.4988` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.0831` n `49` status `ready` deltaP `44.9193` edge `1.308` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9788` n `49` status `ready` deltaP `31.5735` edge `1.0079` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.5567` n `49` status `ready` deltaP `29.2869` edge `0.7641` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9894` n `31` status `ready` deltaP `30.3403` edge `0.6809` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.293` n `49` status `ready` deltaP `41.3513` edge `0.381` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0161` n `49` status `ready` deltaP `51.0381` edge `0.1753` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8038` n `49` status `ready` deltaP `50.5634` edge `0.1508` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0612` n `31` status `ready` deltaP `17.2107` edge `0.3357` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3516` n `49` status `ready` deltaP `45.9277` edge `0.0754` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.5102` n `49` status `ready` deltaP `9.8375` edge `0.272` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4261` n `49` status `ready` deltaP `30.8363` edge `0.0147` maxDD `-0.1146`
- `market_context_high->equity_4h` score `1.8359` n `31` status `ready` deltaP `16.3454` edge `0.0964` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7449` n `31` status `ready` deltaP `22.5414` edge `0.0263` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.7069` n `31` status `ready` deltaP `20.6382` edge `0.0229` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5781` n `49` status `ready` deltaP `22.7663` edge `0.0147` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.4873` n `49` status `ready` deltaP `6.3546` edge `0.1779` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
