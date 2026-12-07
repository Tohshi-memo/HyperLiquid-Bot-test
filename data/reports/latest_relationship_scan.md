# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T09:52:25.573083+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6127`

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

- `news_risk_high->crypto_major_24h` score `87.8454` n `53` status `ready` deltaP `53.98` edge `7.202` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.0494` n `53` status `ready` deltaP `56.8396` edge `5.839` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.8339` n `33` status `ready` deltaP `51.3904` edge `1.8153` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.8894` n `33` status `ready` deltaP `48.9329` edge `1.4979` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.0801` n `53` status `ready` deltaP `37.7424` edge `1.1056` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.193` n `53` status `ready` deltaP `31.7792` edge `1.0341` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.7401` n `53` status `ready` deltaP `30.065` edge `0.7742` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.7865` n `33` status `ready` deltaP `17.5286` edge `0.4334` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4196` n `33` status `ready` deltaP `18.4631` edge `0.3759` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5897` n `53` status `ready` deltaP `40.5431` edge `0.1264` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.613` n `33` status `ready` deltaP `19.3736` edge `0.2243` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2144` n `53` status `ready` deltaP `39.174` edge `0.025` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1371` n `53` status `ready` deltaP `37.4972` edge `0.0357` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.48` n `53` status `ready` deltaP `10.496` edge `0.2651` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `1.9971` n `53` status `ready` deltaP `28.4951` edge `-0.0193` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9847` n `53` status `ready` deltaP `20.5287` edge `0.0789` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.2291` n `53` status `ready` deltaP `4.6266` edge `0.1679` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1964` n `53` status `ready` deltaP `19.5841` edge `0.0041` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.1784` n `33` status `ready` deltaP `17.9047` edge `0.01` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.856` n `53` status `ready` deltaP `13.072` edge `0.0111` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
