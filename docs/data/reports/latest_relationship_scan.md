# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T13:22:31.485294+00:00`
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

- `market_context_high->unknown_4h` score `773.4269` n `36` status `ready` deltaP `4.1159` edge `64.4248` maxDD `0.0`
- `market_context_high->unknown_1h` score `266.2862` n `36` status `ready` deltaP `2.6779` edge `22.1813` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.6404` n `36` status `ready` deltaP `72.5694` edge `5.1529` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.9339` n `36` status `ready` deltaP `67.7083` edge `4.5431` maxDD `0.0`
- `market_context_high->equity_24h` score `30.7268` n `36` status `ready` deltaP `41.3194` edge `2.2851` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.3842` n `36` status `ready` deltaP `55.149` edge `1.8361` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.9638` n `36` status `ready` deltaP `50.4573` edge `1.4106` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.6039` n `53` status `ready` deltaP `35.2853` edge `1.1283` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7237` n `53` status `ready` deltaP `31.5894` edge `0.846` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4797` n `36` status `ready` deltaP `29.5139` edge `0.7689` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4269` n `36` status `ready` deltaP `39.4139` edge `0.4483` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7781` n `36` status `ready` deltaP `47.9167` edge `0.2454` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2325` n `36` status `ready` deltaP `18.6793` edge `0.4629` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.402` n `36` status `ready` deltaP `16.1344` edge `0.3904` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3615` n `53` status `ready` deltaP `40.6984` edge `0.0271` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1481` n `53` status `ready` deltaP `37.6496` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6659` n `53` status `ready` deltaP `11.3942` edge `0.2746` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3423` n `36` status `ready` deltaP `19.4106` edge `0.1087` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0195` n `36` status `ready` deltaP `20.2744` edge `0.0608` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3991` n `53` status `ready` deltaP `21.4134` edge `0.0088` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
