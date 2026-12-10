# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T05:22:29.893326+00:00`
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

- `news_risk_high->crypto_major_24h` score `81.9414` n `49` status `ready` deltaP `46.829` edge `6.6279` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.5272` n `49` status `ready` deltaP `42.5347` edge `5.5937` maxDD `0.0`
- `news_risk_high->unknown_24h` score `41.3879` n `49` status `ready` deltaP `3.2986` edge `3.427` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0313` n `31` status `ready` deltaP `51.9817` edge `1.4894` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.8801` n `49` status `ready` deltaP `44.572` edge `1.2934` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.866` n `49` status `ready` deltaP `31.5735` edge `0.9985` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.4075` n `49` status `ready` deltaP `28.982` edge `0.7537` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.8402` n `31` status `ready` deltaP `30.0354` edge `0.6705` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2846` n `49` status `ready` deltaP `41.3513` edge `0.3803` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.9703` n `49` status `ready` deltaP `50.6909` edge `0.1738` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.7484` n `49` status `ready` deltaP `50.2161` edge `0.1485` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.952` n `31` status `ready` deltaP `17.061` edge `0.3276` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.337` n `49` status `ready` deltaP `45.7753` edge `0.0752` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.4261` n `49` status `ready` deltaP `30.8363` edge `0.0147` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.401` n `49` status `ready` deltaP `9.6878` edge `0.2639` maxDD `-8.2723`
- `market_context_high->equity_4h` score `1.8371` n `31` status `ready` deltaP `16.3454` edge `0.0965` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7449` n `31` status `ready` deltaP `22.5414` edge `0.0263` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.7045` n `31` status `ready` deltaP `20.6382` edge `0.0227` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5599` n `49` status `ready` deltaP `22.6139` edge `0.0142` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3686` n `49` status `ready` deltaP `6.0552` edge `0.17` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
