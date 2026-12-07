# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T15:52:27.155367+00:00`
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

- `news_risk_high->crypto_major_24h` score `88.5676` n `53` status `ready` deltaP `54.8481` edge `7.2564` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.7996` n `53` status `ready` deltaP `57.1868` edge `5.8992` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.1987` n `33` status `ready` deltaP `51.3904` edge `1.8457` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1422` n `33` status `ready` deltaP `49.5427` edge `1.5149` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.7042` n `53` status `ready` deltaP `41.909` edge `1.2965` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5578` n `53` status `ready` deltaP `31.7792` edge `1.0645` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9929` n `53` status `ready` deltaP `30.6748` edge `0.7912` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9531` n `33` status `ready` deltaP `18.5765` edge `0.4403` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5095` n `33` status `ready` deltaP `19.2116` edge `0.3784` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.9492` n `53` status `ready` deltaP `43.1472` edge `0.139` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.6297` n `33` status `ready` deltaP `22.4224` edge `0.2887` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2221` n `53` status `ready` deltaP `38.2594` edge `0.0377` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9942` n `53` status `ready` deltaP `36.8874` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6467` n `53` status `ready` deltaP `11.5439` edge `0.272` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.4362` n `53` status `ready` deltaP `31.7938` edge `-0.0047` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.4124` n `53` status `ready` deltaP `22.7856` edge `0.0995` maxDD `-0.6961`
- `news_risk_high->equity_4h` score `1.3872` n `53` status `ready` deltaP `2.5253` edge `0.1575` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.319` n `53` status `ready` deltaP `5.3751` edge `0.1704` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2423` n `53` status `ready` deltaP `19.889` edge `0.0059` maxDD `-0.1305`
- `market_context_high->fx_4h` score `0.9583` n `33` status `ready` deltaP `15.6181` edge `0.0069` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
