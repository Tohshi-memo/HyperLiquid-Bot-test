# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T15:37:35.742524+00:00`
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

- `news_risk_high->crypto_major_24h` score `88.5088` n `53` status `ready` deltaP `54.8481` edge `7.2515` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.7324` n `53` status `ready` deltaP `57.1868` edge `5.8936` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.1975` n `33` status `ready` deltaP `51.3904` edge `1.8456` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1422` n `33` status `ready` deltaP `49.5427` edge `1.5149` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.5547` n `53` status `ready` deltaP `41.7354` edge `1.2852` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5566` n `53` status `ready` deltaP `31.7792` edge `1.0644` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9929` n `53` status `ready` deltaP `30.6748` edge `0.7912` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9963` n `33` status `ready` deltaP `18.7262` edge `0.4429` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5287` n `33` status `ready` deltaP `19.2116` edge `0.38` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.9257` n `53` status `ready` deltaP `42.9736` edge `0.1382` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.5707` n `33` status `ready` deltaP `22.27` edge `0.2848` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2305` n `53` status `ready` deltaP `38.2594` edge `0.0384` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9942` n `53` status `ready` deltaP `36.8874` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6898` n `53` status `ready` deltaP `11.6936` edge `0.2746` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.4278` n `53` status `ready` deltaP `31.7938` edge `-0.0054` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.3733` n `53` status `ready` deltaP `22.612` edge `0.0974` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3382` n `53` status `ready` deltaP `5.3751` edge `0.172` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.3282` n `53` status `ready` deltaP `2.3729` edge `0.1536` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.2387` n `53` status `ready` deltaP `19.889` edge `0.0056` maxDD `-0.1305`
- `market_context_high->fx_4h` score `0.9583` n `33` status `ready` deltaP `15.6181` edge `0.0069` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
