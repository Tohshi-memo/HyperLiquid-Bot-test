# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T11:52:29.447831+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5727`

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

- `market_context_high->unknown_4h` score `790.9277` n `36` status `ready` deltaP `4.1159` edge `65.8832` maxDD `0.0`
- `market_context_high->unknown_1h` score `269.2214` n `36` status `ready` deltaP `2.6779` edge `22.4259` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.5032` n `36` status `ready` deltaP `72.5694` edge `5.2248` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.7055` n `36` status `ready` deltaP `67.7083` edge `4.6074` maxDD `0.0`
- `market_context_high->equity_24h` score `30.704` n `36` status `ready` deltaP `41.3194` edge `2.2832` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.5354` n `36` status `ready` deltaP `55.149` edge `1.8487` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.109` n `36` status `ready` deltaP `50.4573` edge `1.4227` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7551` n `53` status `ready` deltaP `35.2853` edge `1.1409` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8689` n `53` status `ready` deltaP `31.5894` edge `0.8581` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.502` n `36` status `ready` deltaP `29.6875` edge `0.7696` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3933` n `36` status `ready` deltaP `39.4139` edge `0.4455` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7228` n `36` status `ready` deltaP `47.5694` edge `0.2431` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2973` n `36` status `ready` deltaP `18.5296` edge `0.4693` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4344` n `36` status `ready` deltaP `16.1344` edge `0.3931` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2835` n `53` status `ready` deltaP `39.7837` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1663` n `53` status `ready` deltaP `37.802` edge `0.0361` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7307` n `53` status `ready` deltaP `11.2445` edge `0.281` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3605` n `36` status `ready` deltaP `19.563` edge `0.1092` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0159` n `36` status `ready` deltaP `20.2744` edge `0.0605` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.3982` n `53` status `ready` deltaP `5.0757` edge `0.179` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
