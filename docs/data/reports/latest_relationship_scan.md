# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T03:52:25.467189+00:00`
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

- `market_context_high->unknown_4h` score `968.1371` n `51` status `ready` deltaP `3.6585` edge `80.6537` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.6842` n `51` status `ready` deltaP `3.7131` edge `19.2909` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.3452` n `51` status `ready` deltaP `69.9653` edge `5.229` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6143` n `51` status `ready` deltaP `65.1042` edge `4.4505` maxDD `0.0`
- `market_context_high->equity_24h` score `28.3594` n `51` status `ready` deltaP `38.3681` edge `2.1075` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.1589` n `51` status `ready` deltaP `49.7998` edge `1.7399` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.8474` n `51` status `ready` deltaP `43.6813` edge `1.3372` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0891` n `51` status `ready` deltaP `36.2327` edge `0.4604` maxDD `-1.229`
- `market_context_high->index_24h` score `6.3647` n `51` status `ready` deltaP `42.0139` edge `0.2503` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.032` n `51` status `ready` deltaP `39.4914` edge `0.6024` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `4.6803` n `47` status `ready` deltaP `25.9925` edge `0.6618` maxDD `-14.8033`
- `news_risk_high->crypto_major_4h` score `3.844` n `47` status `ready` deltaP `17.0505` edge `0.6497` maxDD `-17.6435`
- `news_risk_high->crypto_major_1h` score `3.3081` n `59` status `ready` deltaP `14.1124` edge `0.31` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7977` n `47` status `ready` deltaP `33.9063` edge `0.0254` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.1759` n `51` status `ready` deltaP `22.0499` edge `0.062` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.7836` n `51` status `ready` deltaP `9.6924` edge `0.2844` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.3826` n `51` status `ready` deltaP `6.8334` edge `0.2282` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `0.791` n `59` status `ready` deltaP `3.0447` edge `0.1941` maxDD `-6.039`
- `news_risk_high->commodity_4h` score `0.7446` n `47` status `ready` deltaP `20.5371` edge `0.0171` maxDD `-0.6844`
- `news_risk_high->commodity_1h` score `0.4548` n `59` status `ready` deltaP `8.6268` edge `0.0073` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
