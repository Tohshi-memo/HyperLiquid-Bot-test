# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T10:22:31.490042+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `4883`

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

- `market_context_high->unknown_4h` score `706.8557` n `38` status `ready` deltaP `4.1159` edge `58.8772` maxDD `0.0`
- `market_context_high->unknown_1h` score `222.1388` n `38` status `ready` deltaP `2.8206` edge `18.5014` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.3576` n `38` status `ready` deltaP `72.5694` edge `5.296` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `61.2215` n `38` status `ready` deltaP `67.7083` edge `4.6504` maxDD `0.0`
- `market_context_high->equity_24h` score `30.59` n `38` status `ready` deltaP `41.3194` edge `2.2737` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `27.3751` n `38` status `ready` deltaP `55.2952` edge `1.9177` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.8518` n `38` status `ready` deltaP `50.4573` edge `1.4846` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.6891` n `53` status `ready` deltaP `35.2853` edge `1.1354` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8425` n `53` status `ready` deltaP `31.5894` edge `0.8559` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.3016` n `38` status `ready` deltaP `31.4419` edge `0.7412` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.9027` n `38` status `ready` deltaP `39.7063` edge `0.486` maxDD `-0.0388`
- `market_context_high->crypto_major_1h` score `6.8406` n `38` status `ready` deltaP `20.4302` edge `0.5019` maxDD `-2.7775`
- `market_context_high->index_24h` score `6.6754` n `38` status `ready` deltaP `46.5278` edge `0.2461` maxDD `0.0`
- `market_context_high->crypto_alt_1h` score `5.7112` n `38` status `ready` deltaP `18.035` edge `0.4035` maxDD `-1.8238`
- `news_risk_high->commodity_4h` score `3.2333` n `53` status `ready` deltaP `38.5642` edge `0.0366` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2044` n `53` status `ready` deltaP `38.8691` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7199` n `53` status `ready` deltaP `11.2445` edge `0.2801` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1703` n `38` status `ready` deltaP `21.5902` edge `0.0646` maxDD `-0.214`
- `market_context_high->commodity_4h` score `2.064` n `38` status `ready` deltaP `16.8164` edge `0.1028` maxDD `-1.0997`
- `news_risk_high->crypto_alt_1h` score `1.3958` n `53` status `ready` deltaP `5.0757` edge `0.1788` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
