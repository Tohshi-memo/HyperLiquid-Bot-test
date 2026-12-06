# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T17:37:24.356282+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5795`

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

- `market_context_high->unknown_4h` score `739.6817` n `36` status `ready` deltaP `4.1159` edge `61.6127` maxDD `0.0`
- `market_context_high->unknown_1h` score `234.3075` n `36` status `ready` deltaP `2.3785` edge `19.5184` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.1529` n `36` status `ready` deltaP `69.7917` edge `4.8808` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.8202` n `36` status `ready` deltaP `64.7569` edge `4.3033` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5492` n `36` status `ready` deltaP `41.3194` edge `2.2703` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.9104` n `36` status `ready` deltaP `54.3868` edge `1.8017` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.5418` n `36` status `ready` deltaP `49.8476` edge `1.3795` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.1301` n `53` status `ready` deltaP `34.5231` edge `1.0939` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3017` n `53` status `ready` deltaP `30.9797` edge `0.8149` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.3767` n `36` status `ready` deltaP `28.6459` edge `0.7661` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.2235` n `36` status `ready` deltaP `38.9566` edge `0.4344` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8081` n `36` status `ready` deltaP `47.9167` edge `0.2479` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3225` n `36` status `ready` deltaP `18.9787` edge `0.4684` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5075` n `36` status `ready` deltaP `16.8829` edge `0.3942` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2713` n `53` status `ready` deltaP `39.6313` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1931` n `53` status `ready` deltaP `38.1069` edge `0.0363` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7558` n `53` status `ready` deltaP `11.6936` edge `0.2801` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3873` n `36` status `ready` deltaP `19.8679` edge `0.1094` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.9249` n `36` status `ready` deltaP `19.5122` edge `0.058` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4713` n `53` status `ready` deltaP `5.8242` edge `0.1801` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
