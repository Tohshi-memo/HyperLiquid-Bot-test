# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T12:52:27.343441+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.7705` n `53` status `ready` deltaP `54.1536` edge `7.1946` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.1149` n `53` status `ready` deltaP `57.0132` edge `5.8433` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.7531` n `33` status `ready` deltaP `51.0856` edge `1.8106` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.7846` n `33` status `ready` deltaP `48.628` edge `1.4912` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.1804` n `53` status `ready` deltaP `39.8257` edge `1.1834` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1122` n `53` status `ready` deltaP `31.4744` edge `1.0294` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.6353` n `53` status `ready` deltaP `29.7601` edge `0.7675` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9567` n `33` status `ready` deltaP `18.2771` edge `0.4426` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5551` n `33` status `ready` deltaP `19.2116` edge `0.3822` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.6853` n `53` status `ready` deltaP `41.0639` edge `0.1309` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.8857` n `33` status `ready` deltaP `20.5932` edge `0.2389` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2413` n `53` status `ready` deltaP `38.2594` edge `0.0393` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0782` n `53` status `ready` deltaP `37.802` edge `0.0228` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6503` n `53` status `ready` deltaP `11.2445` edge `0.2743` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.1857` n `53` status `ready` deltaP `30.0576` edge `-0.014` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.0046` n `53` status `ready` deltaP `20.7023` edge `0.0794` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3646` n `53` status `ready` deltaP `5.3751` edge `0.1742` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1456` n `53` status `ready` deltaP `19.2792` edge `0.0019` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.0422` n `33` status `ready` deltaP `16.5327` edge `0.0078` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.9039` n `53` status `ready` deltaP `13.5211` edge `0.0121` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
