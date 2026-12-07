# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T12:07:31.154535+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.6198` n `53` status `ready` deltaP `53.98` edge `7.1832` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.9726` n `53` status `ready` deltaP `56.8396` edge `5.8326` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.6883` n `33` status `ready` deltaP `51.0856` edge `1.8052` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.7474` n `33` status `ready` deltaP `48.628` edge `1.4881` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.8351` n `53` status `ready` deltaP `39.3049` edge `1.1581` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0474` n `53` status `ready` deltaP `31.4744` edge `1.024` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.5981` n `53` status `ready` deltaP `29.7601` edge `0.7644` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9124` n `33` status `ready` deltaP `18.1274` edge `0.4399` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5275` n `33` status `ready` deltaP `19.0619` edge `0.3809` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.6245` n `53` status `ready` deltaP `40.5431` edge `0.1293` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.7423` n `33` status `ready` deltaP `20.1358` edge `0.23` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2147` n `53` status `ready` deltaP `38.1069` edge `0.0381` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.1098` n `53` status `ready` deltaP `38.1069` edge `0.0234` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6059` n `53` status `ready` deltaP `11.0948` edge `0.2716` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.1129` n `53` status `ready` deltaP `29.5368` edge `-0.0166` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9401` n `53` status `ready` deltaP `20.1814` edge `0.0775` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.337` n `53` status `ready` deltaP `5.2254` edge `0.1729` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1396` n `53` status `ready` deltaP `19.2792` edge `0.0014` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.0738` n `33` status `ready` deltaP `16.8376` edge `0.0084` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8596` n `53` status `ready` deltaP `13.072` edge `0.0114` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
