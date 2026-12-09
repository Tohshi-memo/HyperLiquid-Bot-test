# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T11:52:30.297929+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9301`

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

- `news_risk_high->crypto_major_24h` score `92.9218` n `50` status `ready` deltaP `57.1042` edge `7.5214` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.4304` n `50` status `ready` deltaP `48.0` edge `5.9115` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.5619` n `50` status `ready` deltaP `44.6944` edge `1.3494` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4657` n `50` status `ready` deltaP `33.1829` edge `1.1266` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.948` n `50` status `ready` deltaP `32.7439` edge `0.857` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.411` n `50` status `ready` deltaP `40.5764` edge `0.396` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0236` n `50` status `ready` deltaP `51.0278` edge `0.176` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.7028` n `50` status `ready` deltaP `50.9514` edge `0.1398` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.475` n `31` status `ready` deltaP `18.7077` edge `0.3602` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3114` n `50` status `ready` deltaP `45.8902` edge `0.0776` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.0177` n `50` status `ready` deltaP `12.1916` edge `0.2986` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.5531` n `50` status `ready` deltaP `32.0183` edge `0.0176` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8551` n `50` status `ready` deltaP `7.8922` edge `0.1983` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.7727` n `50` status `ready` deltaP `7.5244` edge `0.1563` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4946` n `50` status `ready` deltaP `22.0366` edge `0.0126` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4351` n `31` status `ready` deltaP `-0.9465` edge `0.163` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.375` n `50` status `ready` deltaP `18.1796` edge `0.0203` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.416` n `31` status `ready` deltaP `13.0867` edge `0.0052` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2332` n `31` status `ready` deltaP `11.7925` edge `-0.0031` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.2082` n `50` status `ready` deltaP `5.7964` edge `0.0056` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
