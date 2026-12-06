# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T21:52:24.428250+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5827`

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

- `market_context_high->unknown_4h` score `806.6957` n `36` status `ready` deltaP `4.1159` edge `67.1972` maxDD `0.0`
- `market_context_high->unknown_1h` score `227.1098` n `36` status `ready` deltaP `2.5282` edge `18.9176` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `61.0586` n `36` status `ready` deltaP `67.1875` edge `4.6403` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.4628` n `36` status `ready` deltaP `62.5` edge `4.1219` maxDD `0.0`
- `market_context_high->equity_24h` score `30.56` n `36` status `ready` deltaP `41.3194` edge `2.2712` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4313` n `36` status `ready` deltaP `53.1673` edge `1.7699` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2204` n `36` status `ready` deltaP `49.0854` edge `1.3578` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.651` n `53` status `ready` deltaP `33.3036` edge `1.0621` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9803` n `53` status `ready` deltaP `30.2175` edge `0.7932` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `9.9702` n `36` status `ready` deltaP `25.6945` edge `0.7519` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.9483` n `36` status `ready` deltaP `37.7371` edge `0.4196` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8537` n `36` status `ready` deltaP `47.9167` edge `0.2517` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.1342` n `36` status `ready` deltaP `18.3799` edge `0.4567` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.3348` n `36` status `ready` deltaP `16.1344` edge `0.3848` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2737` n `53` status `ready` deltaP `39.6313` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1423` n `53` status `ready` deltaP `37.802` edge `0.0341` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5675` n `53` status `ready` deltaP `11.0948` edge `0.2684` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3365` n `36` status `ready` deltaP `19.563` edge `0.1072` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8629` n `36` status `ready` deltaP `18.9024` edge `0.0569` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3261` n `53` status `ready` deltaP `20.6512` edge `0.0078` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
