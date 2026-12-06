# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T02:22:25.733331+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4261`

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

- `market_context_high->unknown_4h` score `968.1047` n `51` status `ready` deltaP `3.6585` edge `80.651` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.1502` n `51` status `ready` deltaP `3.7131` edge `18.9964` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.2984` n `51` status `ready` deltaP `69.9653` edge `5.2251` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.7271` n `51` status `ready` deltaP `65.1042` edge `4.4599` maxDD `0.0`
- `market_context_high->equity_24h` score `28.18` n `51` status `ready` deltaP `38.1944` edge `2.0937` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4361` n `51` status `ready` deltaP `49.7998` edge `1.763` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.0814` n `51` status `ready` deltaP `44.5959` edge `1.3506` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0793` n `51` status `ready` deltaP `36.0802` edge `0.4606` maxDD `-1.229`
- `market_context_high->index_24h` score `6.2454` n `51` status `ready` deltaP `40.9722` edge `0.2473` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0531` n `51` status `ready` deltaP `39.8387` edge `0.6028` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `3.5521` n `42` status `ready` deltaP `21.4866` edge `0.5522` maxDD `-14.8704`
- `news_risk_high->fx_4h` score `2.6497` n `42` status `ready` deltaP `31.8307` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.2123` n `54` status `ready` deltaP `11.0945` edge `0.2388` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1199` n `51` status `ready` deltaP `21.4401` edge `0.0614` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8927` n `51` status `ready` deltaP `10.4409` edge `0.2934` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4231` n `51` status `ready` deltaP `7.1328` edge `0.2314` maxDD `-5.387`
- `news_risk_high->crypto_major_4h` score `0.9824` n `42` status `ready` deltaP `11.9847` edge `0.3166` maxDD `-17.6435`
- `news_risk_high->crypto_alt_1h` score `0.8036` n `54` status `ready` deltaP `0.4879` edge `0.1767` maxDD `-6.039`
- `market_context_high->commodity_4h` score `0.3655` n `51` status `ready` deltaP `4.6808` edge `0.0755` maxDD `-1.0997`
- `news_risk_high->commodity_4h` score `0.3603` n `42` status `ready` deltaP `14.7649` edge `0.0109` maxDD `-0.7181`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
