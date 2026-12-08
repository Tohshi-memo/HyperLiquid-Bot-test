# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T01:22:27.288380+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5916`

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

- `news_risk_high->crypto_major_24h` score `91.2788` n `53` status `ready` deltaP `60.1027` edge `7.4473` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2151` n `53` status `ready` deltaP `58.2911` edge `6.0098` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.7917` n `53` status `ready` deltaP `47.3725` edge `1.6007` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.9895` n `53` status `ready` deltaP `35.5902` edge `1.1584` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.9536` n `53` status `ready` deltaP `33.1138` edge `0.855` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.8734` n `53` status `ready` deltaP `49.6452` edge `0.1727` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.4533` n `53` status `ready` deltaP `29.2763` edge `0.2263` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.653` n `53` status `ready` deltaP `41.1557` edge `0.0543` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1039` n `53` status `ready` deltaP `35.8948` edge `0.0236` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9525` n `53` status `ready` deltaP `12.2924` edge `0.2925` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5468` n `53` status `ready` deltaP `6.2733` edge `0.1834` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1234` n `53` status `ready` deltaP `18.8219` edge `0.0031` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1159` n `53` status `ready` deltaP `15.9163` edge `0.0138` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9459` n `53` status `ready` deltaP `4.6595` edge `0.1065` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2164` n `53` status `ready` deltaP `5.9739` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3461` n `53` status `ready` deltaP `0.5254` edge `-0.0011` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4751` n `53` status `ready` deltaP `-0.4039` edge `0.0208` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6392` n `53` status `ready` deltaP `-5.0164` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0217` n `53` status `ready` deltaP `-1.6056` edge `0.0189` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
