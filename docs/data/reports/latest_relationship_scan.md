# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T14:07:30.381112+00:00`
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

- `news_risk_high->crypto_major_24h` score `88.0862` n `53` status `ready` deltaP `54.5008` edge `7.2186` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.3645` n `53` status `ready` deltaP `57.0132` edge `5.8641` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.0041` n `33` status `ready` deltaP `51.238` edge `1.8305` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.965` n `33` status `ready` deltaP `48.9329` edge `1.5042` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.7898` n `53` status `ready` deltaP `40.6938` edge `1.2284` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3632` n `53` status `ready` deltaP `31.6268` edge `1.0493` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.8157` n `53` status `ready` deltaP `30.065` edge `0.7805` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.0059` n `33` status `ready` deltaP `18.4268` edge `0.4457` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5527` n `33` status `ready` deltaP `19.2116` edge `0.382` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.792` n `53` status `ready` deltaP `41.932` edge `0.134` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.2491` n `33` status `ready` deltaP `21.3553` edge `0.2641` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2485` n `53` status `ready` deltaP `38.2594` edge `0.0399` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0332` n `53` status `ready` deltaP `37.3447` edge `0.0221` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6995` n `53` status `ready` deltaP `11.3942` edge `0.2774` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.3068` n `53` status `ready` deltaP `30.9257` edge `-0.0097` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.1448` n `53` status `ready` deltaP `21.5703` edge `0.0853` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3622` n `53` status `ready` deltaP `5.3751` edge `0.174` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.183` n `53` status `ready` deltaP `19.4317` edge `0.004` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0066` n `53` status `ready` deltaP `1.4582` edge `0.1329` maxDD `-1.3657`
- `market_context_high->fx_4h` score `0.9973` n `33` status `ready` deltaP `16.0754` edge `0.0071` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
