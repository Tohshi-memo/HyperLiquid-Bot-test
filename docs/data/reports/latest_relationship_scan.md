# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T17:07:36.895912+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9408`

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

- `news_risk_high->crypto_major_24h` score `87.8481` n `50` status `ready` deltaP `53.4583` edge `7.1229` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `72.5575` n `50` status `ready` deltaP `46.2639` edge `5.767` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9761` n `31` status `ready` deltaP `53.2012` edge `1.56` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9125` n `50` status `ready` deltaP `46.2569` edge `1.3682` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3975` n `50` status `ready` deltaP `31.2012` edge `1.0508` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.2895` n `50` status `ready` deltaP `31.0671` edge `0.8133` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.7123` n `31` status `ready` deltaP `31.7123` edge `0.732` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1911` n `50` status `ready` deltaP `39.8819` edge `0.3823` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0912` n `50` status `ready` deltaP `51.7222` edge `0.177` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9411` n `50` status `ready` deltaP `51.125` edge `0.1585` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1727` n `31` status `ready` deltaP `17.9592` edge `0.34` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1066` n `50` status `ready` deltaP `44.3659` edge `0.0707` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7154` n `50` status `ready` deltaP `11.4431` edge `0.2784` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3196` n `50` status `ready` deltaP `29.5793` edge `0.0144` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8127` n `31` status `ready` deltaP `22.9987` edge `0.0289` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7256` n `50` status `ready` deltaP `7.7425` edge `0.1885` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6503` n `31` status `ready` deltaP `20.4858` edge `0.0192` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.6269` n `31` status `ready` deltaP `16.1929` edge `0.08` maxDD `-1.8569`
- `news_risk_high->metal_4h` score `1.4846` n `50` status `ready` deltaP `21.7317` edge `0.0138` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.4417` n `50` status `ready` deltaP `7.6768` edge `0.1277` maxDD `-1.3657`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
