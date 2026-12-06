# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T19:07:36.828012+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5859`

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

- `market_context_high->unknown_4h` score `726.3965` n `36` status `ready` deltaP `4.1159` edge `60.5056` maxDD `0.0`
- `market_context_high->unknown_1h` score `237.689` n `36` status `ready` deltaP `2.5282` edge `19.7992` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `63.0856` n `36` status `ready` deltaP `68.75` edge `4.7988` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.9484` n `36` status `ready` deltaP `63.7153` edge `4.2376` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5756` n `36` status `ready` deltaP `41.3194` edge `2.2725` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.5397` n `36` status `ready` deltaP `53.4722` edge `1.7769` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2624` n `36` status `ready` deltaP `49.0854` edge `1.3613` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.7593` n `53` status `ready` deltaP `33.6085` edge `1.0691` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0223` n `53` status `ready` deltaP `30.2175` edge `0.7967` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.2466` n `36` status `ready` deltaP `27.6042` edge `0.7622` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.0111` n `36` status `ready` deltaP `38.042` edge `0.4228` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8273` n `36` status `ready` deltaP `47.9167` edge `0.2495` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.368` n `36` status `ready` deltaP `19.1284` edge `0.4712` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5482` n `36` status `ready` deltaP `17.0326` edge `0.3966` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2604` n `53` status `ready` deltaP `39.4789` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1907` n `53` status `ready` deltaP `38.1069` edge `0.0361` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8014` n `53` status `ready` deltaP `11.8433` edge `0.2829` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3849` n `36` status `ready` deltaP `19.8679` edge `0.1092` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8349` n `36` status `ready` deltaP `18.5976` edge `0.0566` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5121` n `53` status `ready` deltaP `5.9739` edge `0.1825` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
