# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T11:37:40.738292+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.2324` n `53` status `ready` deltaP `60.6227` edge `7.5233` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.3677` n `53` status `ready` deltaP `51.8786` edge `5.8986` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `20.7065` n `53` status `ready` deltaP `45.2928` edge `1.4408` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.9023` n `53` status `ready` deltaP `34.9805` edge `1.1552` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3447` n `53` status `ready` deltaP `30.8272` edge `0.8195` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.7893` n `53` status `ready` deltaP `36.382` edge `0.3736` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.045` n `53` status `ready` deltaP `51.205` edge `0.1766` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.727` n `53` status `ready` deltaP `40.8508` edge `0.0625` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.161` n `53` status `ready` deltaP `36.0681` edge `0.0272` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0052` n `53` status `ready` deltaP `37.0398` edge `0.0218` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9706` n `53` status `ready` deltaP `11.993` edge `0.296` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4234` n `53` status `ready` deltaP `5.0757` edge `0.1811` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3777` n `53` status `ready` deltaP `20.6512` edge `0.0121` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1399` n `53` status `ready` deltaP `16.2157` edge `0.0138` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.6167` n `53` status `ready` deltaP `3.44` edge `0.0872` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1577` n `53` status `ready` deltaP `5.2254` edge `0.0052` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1173` n `53` status `ready` deltaP `2.7709` edge `0.003` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5074` n `53` status `ready` deltaP `-1.0027` edge `0.0221` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6508` n `53` status `ready` deltaP `-5.1661` edge `-0.0027` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1116` n `53` status `ready` deltaP `-2.6455` edge `0.0143` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
