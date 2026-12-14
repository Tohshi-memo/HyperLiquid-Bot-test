# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T03:52:25.482446+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10718`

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

- `news_risk_high->unknown_4h` score `718.1244` n `39` status `ready` deltaP `-0.2228` edge `59.8524` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `585.0232` n `48` status `ready` deltaP `3.125` edge `48.7311` maxDD `0.0`
- `market_context_high->unknown_4h` score `272.4337` n `53` status `ready` deltaP `5.5827` edge `22.6761` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `70.7722` n `53` status `ready` deltaP `3.0505` edge `5.8844` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6228` n `48` status `ready` deltaP `30.5556` edge `1.0982` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.3907` n `48` status `ready` deltaP `34.2014` edge `1.0806` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `9.7015` n `48` status `ready` deltaP `19.0972` edge `0.8067` maxDD `-8.3781`
- `market_context_high->metal_24h` score `3.2551` n `48` status `ready` deltaP `22.9166` edge `0.1655` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.004` n `48` status `ready` deltaP `26.0416` edge `0.0956` maxDD `-0.1768`
- `market_context_high->crypto_alt_1h` score `2.1253` n `53` status `ready` deltaP `17.1449` edge `0.1054` maxDD `-2.0741`
- `market_context_high->metal_4h` score `2.0524` n `53` status `ready` deltaP `19.0491` edge `0.0663` maxDD `-0.1143`
- `market_context_high->fx_4h` score `2.0231` n `53` status `ready` deltaP `25.2819` edge `0.0217` maxDD `-0.0656`
- `market_context_high->crypto_major_4h` score `1.693` n `53` status `ready` deltaP `5.5741` edge `0.4454` maxDD `-13.5743`
- `news_risk_high->metal_4h` score `1.5993` n `39` status `ready` deltaP `21.0327` edge `0.0272` maxDD `-0.0649`
- `market_context_high->crypto_alt_4h` score `1.5118` n `53` status `ready` deltaP `10.7197` edge `0.2088` maxDD `-3.5821`
- `news_risk_high->commodity_4h` score `1.1662` n `39` status `ready` deltaP `18.7579` edge `0.0576` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `1.0806` n `53` status `ready` deltaP `7.9822` edge `0.1532` maxDD `-2.4297`
- `market_context_high->fx_24h` score `1.0532` n `48` status `ready` deltaP `22.3958` edge `0.0229` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.854` n `39` status `ready` deltaP `15.2674` edge `0.004` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.3769` n `39` status `ready` deltaP `10.0223` edge `0.0072` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
