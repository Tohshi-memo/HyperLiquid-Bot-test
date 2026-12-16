# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T07:52:35.945419+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8505`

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

- `news_risk_high->unknown_4h` score `765.1973` n `39` status `ready` deltaP `2.0638` edge `63.7599` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `761.1649` n `33` status `ready` deltaP `4.8611` edge `63.398` maxDD `0.0`
- `market_context_high->unknown_4h` score `479.8685` n `33` status `ready` deltaP `9.7561` edge `39.924` maxDD `0.0`
- `market_context_high->unknown_1h` score `204.7863` n `33` status `ready` deltaP `3.5974` edge `17.0486` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `49.4379` n `39` status `ready` deltaP `-2.8312` edge `4.1484` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.0157` n `33` status `ready` deltaP `33.4912` edge `1.2607` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.5785` n `33` status `ready` deltaP `38.1471` edge `1.0595` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.9422` n `33` status `ready` deltaP `27.257` edge `1.043` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9402` n `39` status `ready` deltaP `43.5898` edge `0.369` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9882` n `33` status `ready` deltaP `41.5404` edge `0.1307` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.231` n `33` status `ready` deltaP `30.3031` edge `0.1884` maxDD `-5.3512`
- `market_context_high->fx_4h` score `1.8319` n `33` status `ready` deltaP `24.2332` edge `0.0124` maxDD `-0.0372`
- `market_context_high->metal_24h` score `1.73` n `33` status `ready` deltaP `13.9047` edge `0.1792` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6593` n `39` status `ready` deltaP `21.0327` edge `0.0322` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.1696` n `33` status `ready` deltaP `21.6068` edge `0.0465` maxDD `-1.9143`
- `market_context_high->metal_4h` score `1.0831` n `33` status `ready` deltaP `15.9045` edge `0.0547` maxDD `-0.0834`
- `news_risk_high->fx_4h` score `1.0539` n `39` status `ready` deltaP `17.7064` edge `0.0044` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8528` n `39` status `ready` deltaP `15.2518` edge `0.0408` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4259` n `39` status `ready` deltaP `10.9205` edge `0.0075` maxDD `-0.056`
- `market_context_high->fx_24h` score `0.3557` n `33` status `ready` deltaP `9.1541` edge `0.0058` maxDD `-0.3081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
