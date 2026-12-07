# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T08:22:27.581047+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6949`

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

- `news_risk_high->crypto_major_24h` score `88.3398` n `53` status `ready` deltaP `53.98` edge `7.2432` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.3494` n `53` status `ready` deltaP `56.8396` edge `5.864` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.9555` n `32` status `ready` deltaP `51.9055` edge `1.822` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.028` n `32` status `ready` deltaP `49.3902` edge `1.5064` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.9157` n `53` status `ready` deltaP `37.7424` edge `1.0919` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.405` n `53` status `ready` deltaP `32.389` edge `1.0477` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.8703` n `53` status `ready` deltaP `30.5223` edge `0.782` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8368` n `33` status `ready` deltaP `17.6783` edge `0.4366` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4532` n `33` status `ready` deltaP `18.6128` edge `0.3777` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5837` n `53` status `ready` deltaP `40.5431` edge `0.1259` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.6815` n `32` status `ready` deltaP `19.436` edge `0.2296` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2825` n `53` status `ready` deltaP `39.9362` edge `0.0256` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1347` n `53` status `ready` deltaP `37.4972` edge `0.0355` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5304` n `53` status `ready` deltaP `10.6457` edge `0.2683` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.0925` n `53` status `ready` deltaP `21.3967` edge `0.0821` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.0707` n `53` status `ready` deltaP `29.1896` edge `-0.0178` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3007` n `53` status `ready` deltaP `20.4987` edge `0.0067` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2627` n `53` status `ready` deltaP `4.7763` edge `0.1697` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.1569` n `32` status `ready` deltaP `17.5305` edge `0.0107` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8368` n `53` status `ready` deltaP `12.9223` edge `0.0105` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
