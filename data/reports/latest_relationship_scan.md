# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T06:07:31.315744+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6190`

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

- `news_risk_high->crypto_major_24h` score `89.205` n `53` status `ready` deltaP `53.98` edge `7.3153` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.935` n `53` status `ready` deltaP `56.8396` edge `5.9128` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.712` n `53` status `ready` deltaP `37.2215` edge `1.0784` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.7919` n `53` status `ready` deltaP `33.7609` edge `1.0708` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0727` n `53` status `ready` deltaP `31.1321` edge `0.7948` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9891` n `33` status `ready` deltaP `18.5765` edge `0.4433` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5287` n `33` status `ready` deltaP `19.0619` edge `0.381` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5789` n `53` status `ready` deltaP `40.5431` edge `0.1255` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2837` n `53` status `ready` deltaP `39.9362` edge `0.0257` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1797` n `53` status `ready` deltaP `37.9545` edge `0.0362` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6827` n `53` status `ready` deltaP `11.5439` edge `0.275` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.2763` n `53` status `ready` deltaP `22.9592` edge `0.087` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.2557` n `53` status `ready` deltaP `30.7521` edge `-0.0128` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3699` n `53` status `ready` deltaP `21.1085` edge `0.0084` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3382` n `53` status `ready` deltaP `5.2254` edge `0.173` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8248` n `53` status `ready` deltaP `12.7726` edge `0.0105` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.529` n `53` status `ready` deltaP `0.5436` edge `0.0992` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.3242` n `53` status `ready` deltaP `7.1715` edge `0.0061` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.2054` n `33` status `ready` deltaP `13.0013` edge `-0.0167` maxDD `-1.1581`
- `market_context_high->fx_1h` score `0.0135` n `33` status `ready` deltaP `5.8565` edge `0.0018` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
