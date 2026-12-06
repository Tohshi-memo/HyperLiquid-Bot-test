# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T02:37:27.412392+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4285`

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

- `market_context_high->unknown_4h` score `968.1443` n `51` status `ready` deltaP `3.6585` edge `80.6543` maxDD `0.0`
- `market_context_high->unknown_1h` score `227.8358` n `51` status `ready` deltaP `3.7131` edge `18.9702` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.3008` n `51` status `ready` deltaP `69.9653` edge `5.2253` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6923` n `51` status `ready` deltaP `65.1042` edge `4.457` maxDD `0.0`
- `market_context_high->equity_24h` score `28.198` n `51` status `ready` deltaP `38.1944` edge `2.0952` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4157` n `51` status `ready` deltaP `49.7998` edge `1.7613` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.0608` n `51` status `ready` deltaP `44.4435` edge `1.3499` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.1011` n `51` status `ready` deltaP `36.2327` edge `0.4614` maxDD `-1.229`
- `market_context_high->index_24h` score `6.2641` n `51` status `ready` deltaP `41.1458` edge `0.2477` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0418` n `51` status `ready` deltaP `39.665` edge `0.6025` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `3.7928` n `42` status `ready` deltaP `23.7152` edge `0.5632` maxDD `-14.8033`
- `news_risk_high->fx_4h` score `2.828` n `42` status `ready` deltaP `34.0592` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.3299` n `54` status `ready` deltaP `11.0945` edge `0.2486` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1345` n `51` status `ready` deltaP `21.5926` edge `0.0616` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8865` n `51` status `ready` deltaP `10.4409` edge `0.2926` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.434` n `51` status `ready` deltaP `7.2825` edge `0.2318` maxDD `-5.387`
- `news_risk_high->crypto_major_4h` score `1.1743` n `42` status `ready` deltaP `11.9847` edge `0.3412` maxDD `-17.6435`
- `news_risk_high->crypto_alt_1h` score `0.611` n `54` status `ready` deltaP `-1.2143` edge `0.172` maxDD `-6.039`
- `news_risk_high->commodity_4h` score `0.5236` n `42` status `ready` deltaP `16.9933` edge `0.0124` maxDD `-0.6844`
- `market_context_high->commodity_4h` score `0.3521` n `51` status `ready` deltaP `4.5283` edge `0.0754` maxDD `-1.0997`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
