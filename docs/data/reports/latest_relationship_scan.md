# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T23:07:24.716581+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5851`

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

- `market_context_high->unknown_4h` score `682.0949` n `35` status `ready` deltaP `4.1159` edge `56.8138` maxDD `0.0`
- `market_context_high->unknown_1h` score `227.7007` n `35` status `ready` deltaP `2.3695` edge `18.9679` maxDD `-0.3575`
- `news_risk_high->crypto_major_24h` score `88.106` n `32` status `ready` deltaP `45.3125` edge `7.2815` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.379` n `32` status `ready` deltaP `53.125` edge `6.0579` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `60.4022` n `35` status `ready` deltaP `67.1875` edge `4.5856` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.0116` n `35` status `ready` deltaP `62.5` edge `4.0843` maxDD `0.0`
- `market_context_high->equity_24h` score `30.4268` n `35` status `ready` deltaP `41.3194` edge `2.2601` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.3033` n `35` status `ready` deltaP `53.6978` edge `1.7557` maxDD `-0.0727`
- `news_risk_high->equity_24h` score `20.408` n `32` status `ready` deltaP `41.3194` edge `1.4252` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `20.147` n `35` status `ready` deltaP `49.8476` edge `1.3466` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.8797` n `53` status `ready` deltaP `33.9134` edge `1.0771` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1733` n `53` status `ready` deltaP `30.9797` edge `0.8042` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4637` n `35` status `ready` deltaP `27.0783` edge `0.7763` maxDD `-3.1208`
- `market_context_high->equity_4h` score `7.9258` n `35` status `ready` deltaP `38.3406` edge `0.4137` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8273` n `35` status `ready` deltaP `47.9167` edge `0.2495` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `5.6796` n `35` status `ready` deltaP `17.7972` edge `0.4227` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `4.9462` n `35` status `ready` deltaP `15.5517` edge `0.3563` maxDD `-1.8238`
- `news_risk_high->index_24h` score `4.3947` n `32` status `ready` deltaP `38.5417` edge `0.1235` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.4616` n `32` status `ready` deltaP `36.8056` edge `0.0431` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.2725` n `53` status `ready` deltaP `39.6313` edge `0.0268` maxDD `-0.1304`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
