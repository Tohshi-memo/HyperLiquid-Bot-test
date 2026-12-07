# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T19:07:25.765017+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6132`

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

- `news_risk_high->crypto_major_24h` score `89.6785` n `53` status `ready` deltaP `56.5842` edge `7.3374` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.7229` n `53` status `ready` deltaP `58.2285` edge `5.9692` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `20.6692` n `53` status `ready` deltaP `44.166` edge `1.4452` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.717` n `53` status `ready` deltaP `32.389` edge `1.0737` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0749` n `53` status `ready` deltaP `30.9797` edge `0.796` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2749` n `53` status `ready` deltaP `45.4042` edge `0.1511` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.2449` n `53` status `ready` deltaP `38.2594` edge `0.0396` maxDD `-0.2737`
- `news_risk_high->commodity_24h` score `3.0406` n `53` status `ready` deltaP `25.0426` edge `0.1368` maxDD `-0.6961`
- `news_risk_high->fx_4h` score `2.9674` n `53` status `ready` deltaP `36.5825` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.6455` n `53` status `ready` deltaP `32.8354` edge `0.0058` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.6071` n `53` status `ready` deltaP `11.2445` edge `0.2707` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.6945` n `53` status `ready` deltaP `3.5924` edge `0.176` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.2993` n `53` status `ready` deltaP `20.3463` edge `0.0076` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2567` n `53` status `ready` deltaP `4.7763` edge `0.1692` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.9446` n `53` status `ready` deltaP `14.1199` edge `0.0115` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1553` n `53` status `ready` deltaP `5.2254` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2048` n `53` status `ready` deltaP `2.0224` edge `0.0007` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2602` n `53` status `ready` deltaP `-0.7033` edge `0.0407` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6742` n `53` status `ready` deltaP `-5.6152` edge `-0.0027` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2848` n `53` status `ready` deltaP `-5.8406` edge `0.0134` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
