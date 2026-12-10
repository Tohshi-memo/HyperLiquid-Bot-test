# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T06:07:30.131246+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9364`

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

- `news_risk_high->crypto_major_24h` score `81.5013` n `49` status `ready` deltaP `46.3082` edge `6.5947` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.2023` n `49` status `ready` deltaP `42.0139` edge `5.5701` maxDD `0.0`
- `news_risk_high->unknown_24h` score `54.7511` n `49` status `ready` deltaP `3.2986` edge `4.5406` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8077` n `31` status `ready` deltaP `51.6768` edge `1.4728` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.554` n `49` status `ready` deltaP `44.0512` edge `1.2697` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.6424` n `49` status `ready` deltaP `31.2686` edge `0.9819` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.1489` n `49` status `ready` deltaP `28.5247` edge `0.7352` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.5816` n `31` status `ready` deltaP `29.5781` edge `0.652` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.275` n `49` status `ready` deltaP `41.3513` edge `0.3795` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.8974` n `49` status `ready` deltaP `50.17` edge `0.1712` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.6611` n `49` status `ready` deltaP `49.6953` edge `0.1447` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9352` n `31` status `ready` deltaP `17.061` edge `0.3262` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3042` n `49` status `ready` deltaP `45.4704` edge `0.0745` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.4261` n `49` status `ready` deltaP `30.8363` edge `0.0147` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3842` n `49` status `ready` deltaP `9.6878` edge `0.2625` maxDD `-8.2723`
- `market_context_high->equity_4h` score `1.7575` n `31` status `ready` deltaP `16.0405` edge `0.0919` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7449` n `31` status `ready` deltaP `22.5414` edge `0.0263` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.6571` n `31` status `ready` deltaP `20.1809` edge `0.0218` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5357` n `49` status `ready` deltaP `22.4614` edge `0.0132` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3153` n `49` status `ready` deltaP `17.7166` edge `0.0183` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
