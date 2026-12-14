# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T15:22:28.117827+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `902.2201` n `48` status `ready` deltaP `3.6458` edge `75.1607` maxDD `0.0`
- `news_risk_high->unknown_4h` score `758.0776` n `39` status `ready` deltaP `0.9967` edge `63.1737` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `472.1436` n `32` status `ready` deltaP `-5.7292` edge `39.3932` maxDD `-0.1095`
- `market_context_high->unknown_4h` score `393.5439` n `48` status `ready` deltaP `8.689` edge `32.7374` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.9465` n `48` status `ready` deltaP `2.9192` edge `13.8998` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.9313` n `48` status `ready` deltaP `31.0764` edge `1.1031` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.987` n `48` status `ready` deltaP `27.4305` edge `1.0551` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `7.8869` n `32` status `ready` deltaP `47.2222` edge `0.352` maxDD `-0.0993`
- `market_context_high->crypto_major_24h` score `6.8412` n `48` status `ready` deltaP `19.7916` edge `0.8234` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.4122` n `48` status `ready` deltaP `29.5223` edge `0.0255` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.121` n `48` status `ready` deltaP `29.5139` edge `0.0997` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0765` n `48` status `ready` deltaP `23.2639` edge `0.1654` maxDD `-1.6753`
- `market_context_high->metal_4h` score `1.9275` n `48` status `ready` deltaP `17.6829` edge `0.065` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.5689` n `39` status `ready` deltaP `20.7278` edge `0.0267` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2554` n `48` status `ready` deltaP `13.261` edge `0.0588` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2483` n `48` status `ready` deltaP `17.882` edge `0.022` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9073` n `39` status `ready` deltaP `16.014` edge `0.0427` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8685` n `39` status `ready` deltaP `15.4198` edge `0.0042` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7872` n `48` status `ready` deltaP `6.3516` edge `0.1097` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6618` n `48` status `ready` deltaP `15.3318` edge `0.0044` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
