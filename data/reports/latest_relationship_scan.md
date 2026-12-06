# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T18:52:29.075818+00:00`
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

- `market_context_high->unknown_4h` score `725.5925` n `36` status `ready` deltaP `4.1159` edge `60.4386` maxDD `0.0`
- `market_context_high->unknown_1h` score `239.7794` n `36` status `ready` deltaP `2.5282` edge `19.9734` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `63.2999` n `36` status `ready` deltaP `68.9236` edge `4.8155` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.1135` n `36` status `ready` deltaP `63.8889` edge `4.2502` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5828` n `36` status `ready` deltaP `41.3194` edge `2.2731` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.6167` n `36` status `ready` deltaP `53.6246` edge `1.7823` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.3202` n `36` status `ready` deltaP `49.2378` edge `1.3651` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.8363` n `53` status `ready` deltaP `33.7609` edge `1.0745` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0801` n `53` status `ready` deltaP `30.3699` edge `0.8005` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.2712` n `36` status `ready` deltaP `27.7778` edge `0.7631` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.0473` n `36` status `ready` deltaP `38.1944` edge `0.4248` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8249` n `36` status `ready` deltaP `47.9167` edge `0.2493` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3692` n `36` status `ready` deltaP `19.1284` edge `0.4713` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5458` n `36` status `ready` deltaP `17.0326` edge `0.3964` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2604` n `53` status `ready` deltaP `39.4789` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1931` n `53` status `ready` deltaP `38.1069` edge `0.0363` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8026` n `53` status `ready` deltaP `11.8433` edge `0.283` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3873` n `36` status `ready` deltaP `19.8679` edge `0.1094` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8507` n `36` status `ready` deltaP `18.75` edge `0.0569` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5097` n `53` status `ready` deltaP `5.9739` edge `0.1823` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
