# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T20:37:56.436915+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `91.5617` n `53` status `ready` deltaP `58.4939` edge `7.4816` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.4553` n `53` status `ready` deltaP `46.4229` edge `5.7756` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.2013` n `53` status `ready` deltaP `40.8674` edge `1.1782` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6319` n `53` status `ready` deltaP `33.7609` edge `1.1408` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3733` n `53` status `ready` deltaP `30.6748` edge `0.8229` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5189` n `53` status `ready` deltaP `40.1467` edge `0.4093` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.7637` n `53` status `ready` deltaP `48.5292` edge `0.171` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.9467` n `53` status `ready` deltaP `40.4743` edge `0.0633` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.9116` n `53` status `ready` deltaP `41.613` edge `0.0728` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9566` n `53` status `ready` deltaP `36.5825` edge `0.0208` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8843` n `53` status `ready` deltaP `11.3942` edge `0.2928` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5253` n `53` status `ready` deltaP `5.8242` edge `0.1846` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4087` n `53` status `ready` deltaP `21.4134` edge `0.0096` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3256` n `53` status `ready` deltaP `17.7127` edge `0.0193` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.3195` n `53` status `ready` deltaP `5.879` edge `0.1295` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1397` n `53` status `ready` deltaP `5.0757` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1844` n `53` status `ready` deltaP `2.1721` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3395` n `53` status `ready` deltaP `-0.2542` edge `0.0311` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6306` n `53` status `ready` deltaP `-4.8667` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3143` n `53` status `ready` deltaP `-5.4934` edge `0.0073` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
