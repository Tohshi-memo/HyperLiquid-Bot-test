# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T18:37:28.889878+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9493`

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

- `news_risk_high->crypto_major_24h` score `86.602` n `50` status `ready` deltaP `52.4167` edge `7.026` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `72.0802` n `50` status `ready` deltaP `45.7431` edge `5.7307` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.8529` n `31` status `ready` deltaP `52.5915` edge `1.5538` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.0469` n `50` status `ready` deltaP `46.2569` edge `1.3794` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2744` n `50` status `ready` deltaP `30.5915` edge `1.0446` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.2437` n `50` status `ready` deltaP `30.9146` edge `0.8105` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.6665` n `31` status `ready` deltaP `31.5598` edge `0.7292` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1935` n `50` status `ready` deltaP `39.8819` edge `0.3825` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1032` n `50` status `ready` deltaP `51.7222` edge `0.178` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9831` n `50` status `ready` deltaP `51.125` edge `0.162` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2111` n `31` status `ready` deltaP `18.1089` edge `0.3422` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1904` n `50` status `ready` deltaP `45.128` edge `0.0726` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7538` n `50` status `ready` deltaP `11.5928` edge `0.2806` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3208` n `50` status `ready` deltaP `29.5793` edge `0.0145` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8139` n `31` status `ready` deltaP `22.9987` edge `0.029` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7435` n `50` status `ready` deltaP `7.7425` edge `0.19` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5797` n `31` status `ready` deltaP `19.7236` edge `0.0184` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5138` n `50` status `ready` deltaP `22.0366` edge `0.0142` maxDD `-0.1305`
- `market_context_high->equity_4h` score `1.4123` n `31` status `ready` deltaP `15.4307` edge `0.0672` maxDD `-1.8569`
- `market_context_high->crypto_alt_1h` score `1.3236` n `31` status `ready` deltaP `-1.0962` edge `0.1547` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
