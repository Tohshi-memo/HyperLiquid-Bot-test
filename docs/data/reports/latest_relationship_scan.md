# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T13:37:27.196084+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5735`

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

- `market_context_high->unknown_4h` score `768.6725` n `36` status `ready` deltaP `4.1159` edge `64.0286` maxDD `0.0`
- `market_context_high->unknown_1h` score `266.2718` n `36` status `ready` deltaP `2.5282` edge `22.1811` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.4628` n `36` status `ready` deltaP `72.5694` edge `5.1381` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.7568` n `36` status `ready` deltaP `67.5347` edge `4.5295` maxDD `0.0`
- `market_context_high->equity_24h` score `30.7064` n `36` status `ready` deltaP `41.3194` edge `2.2834` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.3578` n `36` status `ready` deltaP `55.149` edge `1.8339` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.935` n `36` status `ready` deltaP `50.4573` edge `1.4082` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5775` n `53` status `ready` deltaP `35.2853` edge `1.1261` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6949` n `53` status `ready` deltaP `31.5894` edge `0.8436` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4797` n `36` status `ready` deltaP `29.5139` edge `0.7689` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4293` n `36` status `ready` deltaP `39.4139` edge `0.4485` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7805` n `36` status `ready` deltaP `47.9167` edge `0.2456` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2757` n `36` status `ready` deltaP `18.829` edge `0.4655` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4128` n `36` status `ready` deltaP `16.1344` edge `0.3913` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3737` n `53` status `ready` deltaP `40.8508` edge `0.0271` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1347` n `53` status `ready` deltaP `37.4972` edge `0.0355` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7091` n `53` status `ready` deltaP `11.5439` edge `0.2772` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3289` n `36` status `ready` deltaP `19.2582` edge `0.1086` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0195` n `36` status `ready` deltaP `20.2744` edge `0.0608` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.4003` n `53` status `ready` deltaP `21.4134` edge `0.0089` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
