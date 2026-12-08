# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T10:22:31.913344+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `92.2708` n `53` status `ready` deltaP `60.6227` edge `7.5265` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.7143` n `53` status `ready` deltaP `52.7451` edge `5.9217` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.1971` n `53` status `ready` deltaP `46.1594` edge `1.4759` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0349` n `53` status `ready` deltaP `35.4378` edge `1.1632` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4871` n `53` status `ready` deltaP `31.437` edge `0.8273` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.5376` n `53` status `ready` deltaP `35.5155` edge `0.3584` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.1077` n `53` status `ready` deltaP `51.8982` edge `0.1772` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.6754` n `53` status `ready` deltaP `40.8508` edge `0.0582` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1598` n `53` status `ready` deltaP `36.0681` edge `0.0271` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.049` n `53` status `ready` deltaP `37.4972` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.997` n `53` status `ready` deltaP `12.1427` edge `0.2972` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4042` n `53` status `ready` deltaP `4.926` edge `0.1805` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3849` n `53` status `ready` deltaP `20.6512` edge `0.0127` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1674` n `53` status `ready` deltaP `16.5151` edge `0.0141` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.554` n `53` status `ready` deltaP `3.1351` edge `0.084` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.208` n `53` status `ready` deltaP `5.8242` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1652` n `53` status `ready` deltaP `2.3218` edge `0.002` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5793` n `53` status `ready` deltaP `-1.3021` edge `0.0181` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6773` n `53` status `ready` deltaP `-5.6152` edge `-0.0031` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0964` n `53` status `ready` deltaP `-2.4722` edge `0.0151` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
