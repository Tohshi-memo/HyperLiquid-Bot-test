# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T12:07:26.025785+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5792`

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

- `market_context_high->unknown_4h` score `787.0145` n `36` status `ready` deltaP `4.1159` edge `65.5571` maxDD `0.0`
- `market_context_high->unknown_1h` score `269.2406` n `36` status `ready` deltaP `2.6779` edge `22.4275` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.4348` n `36` status `ready` deltaP `72.5694` edge `5.2191` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.6383` n `36` status `ready` deltaP `67.7083` edge `4.6018` maxDD `0.0`
- `market_context_high->equity_24h` score `30.7172` n `36` status `ready` deltaP `41.3194` edge `2.2843` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.5474` n `36` status `ready` deltaP `55.149` edge `1.8497` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.103` n `36` status `ready` deltaP `50.4573` edge `1.4222` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7671` n `53` status `ready` deltaP `35.2853` edge `1.1419` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8629` n `53` status `ready` deltaP `31.5894` edge `0.8576` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.5008` n `36` status `ready` deltaP `29.6875` edge `0.7695` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4005` n `36` status `ready` deltaP `39.4139` edge `0.4461` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7426` n `36` status `ready` deltaP `47.7431` edge `0.2436` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3189` n `36` status `ready` deltaP `18.6793` edge `0.4701` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4344` n `36` status `ready` deltaP `16.1344` edge `0.3931` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2957` n `53` status `ready` deltaP `39.9362` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1651` n `53` status `ready` deltaP `37.802` edge `0.036` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7523` n `53` status `ready` deltaP `11.3942` edge `0.2818` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3593` n `36` status `ready` deltaP `19.563` edge `0.1091` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0171` n `36` status `ready` deltaP `20.2744` edge `0.0606` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.3982` n `53` status `ready` deltaP `5.0757` edge `0.179` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
