# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T16:37:28.750458+00:00`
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

- `market_context_high->unknown_4h` score `761.1449` n `36` status `ready` deltaP `4.1159` edge `63.4013` maxDD `0.0`
- `market_context_high->unknown_1h` score `233.1411` n `36` status `ready` deltaP `2.3785` edge `19.4212` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.9117` n `36` status `ready` deltaP `70.4861` edge `4.9394` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.4301` n `36` status `ready` deltaP `65.4514` edge `4.3495` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5612` n `36` status `ready` deltaP `41.3194` edge `2.2713` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.0384` n `36` status `ready` deltaP `54.9966` edge `1.8083` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.6542` n `36` status `ready` deltaP `50.4573` edge `1.3848` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.2581` n `53` status `ready` deltaP `35.1329` edge `1.1005` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4141` n `53` status `ready` deltaP `31.5894` edge `0.8202` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4502` n `36` status `ready` deltaP `29.3403` edge `0.7676` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3333` n `36` status `ready` deltaP `39.4139` edge `0.4405` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8021` n `36` status `ready` deltaP `47.9167` edge `0.2474` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2853` n `36` status `ready` deltaP `18.9787` edge `0.4653` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4295` n `36` status `ready` deltaP `16.5835` edge `0.3897` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3103` n `53` status `ready` deltaP `40.0886` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1383` n `53` status `ready` deltaP `37.4972` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7186` n `53` status `ready` deltaP `11.6936` edge `0.277` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3325` n `36` status `ready` deltaP `19.2582` edge `0.1089` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.9857` n `36` status `ready` deltaP `20.122` edge `0.059` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3979` n `53` status `ready` deltaP `21.4134` edge `0.0087` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
