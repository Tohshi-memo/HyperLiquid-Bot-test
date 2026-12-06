# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T16:22:28.278271+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5761`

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

- `market_context_high->unknown_4h` score `761.6033` n `36` status `ready` deltaP `4.1159` edge `63.4395` maxDD `0.0`
- `market_context_high->unknown_1h` score `233.8539` n `36` status `ready` deltaP `2.3785` edge `19.4806` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `65.18` n `36` status `ready` deltaP `70.6597` edge `4.9606` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.6624` n `36` status `ready` deltaP `65.625` edge `4.3677` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5828` n `36` status `ready` deltaP `41.3194` edge `2.2731` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.0662` n `36` status `ready` deltaP `55.149` edge `1.8096` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.6722` n `36` status `ready` deltaP `50.4573` edge `1.3863` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.2859` n `53` status `ready` deltaP `35.2853` edge `1.1018` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4321` n `53` status `ready` deltaP `31.5894` edge `0.8217` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4713` n `36` status `ready` deltaP `29.5139` edge `0.7682` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3405` n `36` status `ready` deltaP `39.4139` edge `0.4411` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8021` n `36` status `ready` deltaP `47.9167` edge `0.2474` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.308` n `36` status `ready` deltaP `19.1284` edge `0.4662` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4367` n `36` status `ready` deltaP `16.5835` edge `0.3903` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3225` n `53` status `ready` deltaP `40.2411` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1383` n `53` status `ready` deltaP `37.4972` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7414` n `53` status `ready` deltaP `11.8433` edge `0.2779` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3325` n `36` status `ready` deltaP `19.2582` edge `0.1089` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0003` n `36` status `ready` deltaP `20.2744` edge `0.0592` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4005` n `53` status `ready` deltaP `5.5248` edge `0.1762` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
