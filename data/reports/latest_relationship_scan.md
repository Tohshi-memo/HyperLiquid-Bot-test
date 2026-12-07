# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T14:22:28.602771+00:00`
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

- `news_risk_high->crypto_major_24h` score `88.1474` n `53` status `ready` deltaP `54.5008` edge `7.2237` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.4149` n `53` status `ready` deltaP `57.0132` edge `5.8683` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.0521` n `33` status `ready` deltaP `51.238` edge `1.8345` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.012` n `33` status `ready` deltaP `49.0854` edge `1.5071` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.9153` n `53` status `ready` deltaP `40.8674` edge `1.2377` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.4112` n `53` status `ready` deltaP `31.6268` edge `1.0533` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.8627` n `53` status `ready` deltaP `30.2175` edge `0.7834` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.0203` n `33` status `ready` deltaP `18.5765` edge `0.4459` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5515` n `33` status `ready` deltaP `19.2116` edge `0.3819` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.8131` n `53` status `ready` deltaP `42.1056` edge `0.1346` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.3213` n `33` status `ready` deltaP `21.5078` edge `0.2691` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2473` n `53` status `ready` deltaP `38.2594` edge `0.0398` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0198` n `53` status `ready` deltaP `37.1923` edge `0.022` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7139` n `53` status `ready` deltaP `11.5439` edge `0.2776` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.3315` n `53` status `ready` deltaP `31.0993` edge `-0.0088` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.1779` n `53` status `ready` deltaP `21.7439` edge `0.0869` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.361` n `53` status `ready` deltaP `5.3751` edge `0.1739` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2024` n `53` status `ready` deltaP `19.5841` edge `0.0046` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0788` n `53` status `ready` deltaP `1.6107` edge `0.1379` maxDD `-1.3657`
- `market_context_high->fx_4h` score `0.9839` n `33` status `ready` deltaP `15.923` edge `0.007` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
