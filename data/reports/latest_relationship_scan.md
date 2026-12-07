# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T12:37:22.325553+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.6894` n `53` status `ready` deltaP `53.98` edge `7.189` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.041` n `53` status `ready` deltaP `56.8396` edge `5.8383` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.7315` n `33` status `ready` deltaP `51.0856` edge `1.8088` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.7726` n `33` status `ready` deltaP `48.628` edge `1.4902` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.0609` n `53` status `ready` deltaP `39.6521` edge `1.1746` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0906` n `53` status `ready` deltaP `31.4744` edge `1.0276` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.6233` n `53` status `ready` deltaP `29.7601` edge `0.7665` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9519` n `33` status `ready` deltaP `18.2771` edge `0.4422` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5527` n `33` status `ready` deltaP `19.2116` edge `0.382` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.6642` n `53` status `ready` deltaP `40.8903` edge `0.1303` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.8375` n `33` status `ready` deltaP `20.4407` edge `0.2359` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2353` n `53` status `ready` deltaP `38.2594` edge `0.0388` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0806` n `53` status `ready` deltaP `37.802` edge `0.023` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6455` n `53` status `ready` deltaP `11.2445` edge `0.2739` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.161` n `53` status `ready` deltaP `29.884` edge `-0.0149` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9799` n `53` status `ready` deltaP `20.5287` edge `0.0785` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3622` n `53` status `ready` deltaP `5.3751` edge `0.174` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1432` n `53` status `ready` deltaP `19.2792` edge `0.0017` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.0446` n `33` status `ready` deltaP `16.5327` edge `0.008` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8907` n `53` status `ready` deltaP `13.3714` edge `0.012` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
