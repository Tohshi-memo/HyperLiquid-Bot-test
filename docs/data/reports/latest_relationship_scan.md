# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T11:44:16.231444+00:00`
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

- `market_context_high->unknown_4h` score `791.9309` n `36` status `ready` deltaP `4.1159` edge `65.9668` maxDD `0.0`
- `market_context_high->unknown_1h` score `269.2586` n `36` status `ready` deltaP `2.8276` edge `22.428` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.5524` n `36` status `ready` deltaP `72.5694` edge `5.2289` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.7595` n `36` status `ready` deltaP `67.7083` edge `4.6119` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6788` n `36` status `ready` deltaP `41.3194` edge `2.2811` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.5246` n `36` status `ready` deltaP `55.149` edge `1.8478` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.109` n `36` status `ready` deltaP `50.4573` edge `1.4227` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7443` n `53` status `ready` deltaP `35.2853` edge `1.14` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8689` n `53` status `ready` deltaP `31.5894` edge `0.8581` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.502` n `36` status `ready` deltaP `29.6875` edge `0.7696` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3813` n `36` status `ready` deltaP `39.4139` edge `0.4445` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7017` n `36` status `ready` deltaP `47.3958` edge `0.2425` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3105` n `36` status `ready` deltaP `18.6793` edge `0.4694` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4344` n `36` status `ready` deltaP `16.1344` edge `0.3931` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2701` n `53` status `ready` deltaP `39.6313` edge `0.0266` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1797` n `53` status `ready` deltaP `37.9545` edge `0.0362` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7439` n `53` status `ready` deltaP `11.3942` edge `0.2811` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3739` n `36` status `ready` deltaP `19.7155` edge `0.1093` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0147` n `36` status `ready` deltaP `20.2744` edge `0.0604` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.3982` n `53` status `ready` deltaP `5.0757` edge `0.179` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
