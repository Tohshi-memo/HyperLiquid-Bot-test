# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T04:07:38.939449+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4345`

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

- `market_context_high->unknown_4h` score `967.9739` n `51` status `ready` deltaP `3.6585` edge `80.6401` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.7598` n `51` status `ready` deltaP `3.7131` edge `19.2972` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.3668` n `51` status `ready` deltaP `69.9653` edge `5.2308` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6179` n `51` status `ready` deltaP `65.1042` edge `4.4508` maxDD `0.0`
- `market_context_high->equity_24h` score `28.3966` n `51` status `ready` deltaP `38.3681` edge `2.1106` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.1145` n `51` status `ready` deltaP `49.7998` edge `1.7362` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.8196` n `51` status `ready` deltaP `43.5289` edge `1.3359` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0843` n `51` status `ready` deltaP `36.2327` edge `0.46` maxDD `-1.229`
- `market_context_high->index_24h` score `6.3858` n `51` status `ready` deltaP `42.1875` edge `0.2509` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.032` n `51` status `ready` deltaP `39.4914` edge `0.6024` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `4.7008` n `48` status `ready` deltaP `26.372` edge `0.6619` maxDD `-14.8033`
- `news_risk_high->crypto_major_4h` score `4.2419` n `48` status `ready` deltaP `17.937` edge `0.6948` maxDD `-17.6435`
- `news_risk_high->crypto_major_1h` score `3.4068` n `60` status `ready` deltaP `14.7904` edge `0.3137` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.8356` n `48` status `ready` deltaP `34.3496` edge `0.0256` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.1747` n `51` status `ready` deltaP `22.0499` edge `0.0619` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.7781` n `51` status `ready` deltaP `9.6924` edge `0.2837` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.3833` n `51` status `ready` deltaP `6.8334` edge `0.2283` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `0.8288` n `60` status `ready` deltaP `3.8922` edge `0.1933` maxDD `-6.039`
- `news_risk_high->commodity_4h` score `0.7829` n `48` status `ready` deltaP `21.1382` edge `0.018` maxDD `-0.6844`
- `news_risk_high->commodity_1h` score `0.3291` n `60` status `ready` deltaP `9.2116` edge `0.0077` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
