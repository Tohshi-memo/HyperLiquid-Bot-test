# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T15:07:28.660300+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `88.3912` n `53` status `ready` deltaP `54.8481` edge `7.2417` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.616` n `53` status `ready` deltaP `57.1868` edge `5.8839` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.1795` n `33` status `ready` deltaP `51.3904` edge `1.8441` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1168` n `33` status `ready` deltaP `49.3902` edge `1.5138` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.3026` n `53` status `ready` deltaP `41.3882` edge `1.2665` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5386` n `53` status `ready` deltaP `31.7792` edge `1.0629` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9675` n `53` status `ready` deltaP `30.5223` edge `0.7901` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.0371` n `33` status `ready` deltaP `18.7262` edge `0.4463` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5503` n `33` status `ready` deltaP `19.2116` edge `0.3818` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.8811` n `53` status `ready` deltaP `42.6264` edge `0.1368` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.4851` n `33` status `ready` deltaP `21.9651` edge `0.2797` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2425` n `53` status `ready` deltaP `38.2594` edge `0.0394` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0198` n `53` status `ready` deltaP `37.1923` edge `0.022` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7306` n `53` status `ready` deltaP `11.6936` edge `0.278` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.4007` n `53` status `ready` deltaP `31.6201` edge `-0.0065` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.2952` n `53` status `ready` deltaP `22.2648` edge `0.0932` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3598` n `53` status `ready` deltaP `5.3751` edge `0.1738` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.2426` n `53` status `ready` deltaP `2.068` edge `0.1485` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.2351` n `53` status `ready` deltaP `19.889` edge `0.0053` maxDD `-0.1305`
- `market_context_high->fx_4h` score `0.9839` n `33` status `ready` deltaP `15.923` edge `0.007` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
