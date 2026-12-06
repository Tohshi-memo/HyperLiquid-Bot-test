# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T19:31:15.830587+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5883`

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

- `market_context_high->unknown_4h` score `725.9859` n `36` status `ready` deltaP `3.9634` edge `60.4724` maxDD `0.0`
- `market_context_high->unknown_1h` score `234.0254` n `36` status `ready` deltaP `2.5282` edge `19.4939` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `62.6654` n `36` status `ready` deltaP `68.4028` edge `4.7661` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.6242` n `36` status `ready` deltaP `63.3681` edge `4.2129` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5564` n `36` status `ready` deltaP `41.3194` edge `2.2709` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4857` n `36` status `ready` deltaP `53.4722` edge `1.7724` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2228` n `36` status `ready` deltaP `49.0854` edge `1.358` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.7053` n `53` status `ready` deltaP `33.6085` edge `1.0646` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9827` n `53` status `ready` deltaP `30.2175` edge `0.7934` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.1936` n `36` status `ready` deltaP `27.257` edge `0.7601` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.9519` n `36` status `ready` deltaP `37.7371` edge `0.4199` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8321` n `36` status `ready` deltaP `47.9167` edge `0.2499` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3417` n `36` status `ready` deltaP `18.9787` edge `0.47` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5458` n `36` status `ready` deltaP `17.0326` edge `0.3964` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1871` n `53` status `ready` deltaP `38.1069` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.775` n `53` status `ready` deltaP `11.6936` edge `0.2817` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3813` n `36` status `ready` deltaP `19.8679` edge `0.1089` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8081` n `36` status `ready` deltaP `18.2927` edge `0.0564` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5097` n `53` status `ready` deltaP `5.9739` edge `0.1823` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
