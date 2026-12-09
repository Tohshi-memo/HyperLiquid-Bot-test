# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T21:07:38.041365+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9418`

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

- `news_risk_high->crypto_major_24h` score `84.5731` n `50` status `ready` deltaP `50.6806` edge `6.8685` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `71.3662` n `50` status `ready` deltaP `45.7431` edge `5.6712` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9489` n `31` status `ready` deltaP `52.5915` edge `1.5618` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.1957` n `50` status `ready` deltaP `46.2569` edge `1.3918` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3704` n `50` status `ready` deltaP `30.5915` edge `1.0526` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.4167` n `50` status `ready` deltaP `31.0671` edge `0.8239` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.8395` n `31` status `ready` deltaP `31.7123` edge `0.7426` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1587` n `50` status `ready` deltaP `39.8819` edge `0.3796` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1899` n `50` status `ready` deltaP `52.4167` edge `0.1806` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.1119` n `50` status `ready` deltaP `51.8194` edge `0.1681` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2555` n `31` status `ready` deltaP `17.9592` edge `0.3469` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2182` n `50` status `ready` deltaP `45.2805` edge `0.0739` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7982` n `50` status `ready` deltaP `11.4431` edge `0.2853` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3232` n `50` status `ready` deltaP `29.5793` edge `0.0147` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8163` n `31` status `ready` deltaP `22.9987` edge `0.0292` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7975` n `50` status `ready` deltaP `7.8922` edge `0.1935` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5553` n `31` status `ready` deltaP `19.4187` edge `0.0184` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5016` n `50` status `ready` deltaP `21.8841` edge `0.0142` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.3775` n `31` status `ready` deltaP `-0.9465` edge `0.1582` maxDD `-1.6343`
- `market_context_high->equity_4h` score `1.3447` n `31` status `ready` deltaP `15.1259` edge `0.0636` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
