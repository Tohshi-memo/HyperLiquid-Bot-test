# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T18:07:28.839615+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5835`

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

- `market_context_high->unknown_4h` score `733.9973` n `36` status `ready` deltaP `4.1159` edge `61.139` maxDD `0.0`
- `market_context_high->unknown_1h` score `235.6886` n `36` status `ready` deltaP `2.5282` edge `19.6325` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `63.8636` n `36` status `ready` deltaP `69.4444` edge `4.859` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.5812` n `36` status `ready` deltaP `64.4097` edge `4.2857` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5756` n `36` status `ready` deltaP `41.3194` edge `2.2725` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.7973` n `36` status `ready` deltaP `54.082` edge `1.7943` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.4622` n `36` status `ready` deltaP `49.5427` edge `1.3749` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.0169` n `53` status `ready` deltaP `34.2183` edge `1.0865` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2221` n `53` status `ready` deltaP `30.6748` edge `0.8103` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.3369` n `36` status `ready` deltaP `28.2986` edge `0.7651` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.1487` n `36` status `ready` deltaP `38.6517` edge `0.4302` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8165` n `36` status `ready` deltaP `47.9167` edge `0.2486` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.386` n `36` status `ready` deltaP `19.2781` edge `0.4717` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5674` n `36` status `ready` deltaP `17.1823` edge `0.3972` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1809` n `53` status `ready` deltaP `37.9545` edge `0.0363` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8194` n `53` status `ready` deltaP `11.993` edge `0.2834` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3751` n `36` status `ready` deltaP `19.7155` edge `0.1094` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8945` n `36` status `ready` deltaP `19.2073` edge `0.0575` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5312` n `53` status `ready` deltaP `6.1236` edge `0.1831` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
