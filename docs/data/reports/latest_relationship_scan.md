# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T02:37:26.692048+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11047`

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

- `news_risk_high->unknown_24h` score `817.2025` n `36` status `ready` deltaP `3.6458` edge `68.0759` maxDD `0.0`
- `risk_on_high->unknown_24h` score `676.9321` n `54` status `ready` deltaP `3.6458` edge `56.3867` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `676.9321` n `54` status `ready` deltaP `3.6458` edge `56.3867` maxDD `0.0`
- `market_context_high->unknown_24h` score `544.2829` n `235` status `ready` deltaP `3.6458` edge `45.3326` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.5848` n `54` status `ready` deltaP `5.6402` edge `19.1778` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.5848` n `54` status `ready` deltaP `5.6402` edge `19.1778` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.7639` n `245` status `ready` deltaP `1.5586` edge `11.9872` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `131.1156` n `43` status `ready` deltaP `5.6402` edge `10.8887` maxDD `0.0`
- `news_risk_high->unknown_1h` score `74.5799` n `43` status `ready` deltaP `-5.6504` edge `6.2742` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.0868` n `54` status `ready` deltaP `-7.8898` edge `4.0035` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.0868` n `54` status `ready` deltaP `-7.8898` edge `4.0035` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.9621` n `245` status `ready` deltaP `0.0165` edge `2.9404` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `20.0517` n `36` status `ready` deltaP `42.882` edge `1.473` maxDD `-5.6991`
- `news_risk_high->equity_24h` score `9.7715` n `36` status `ready` deltaP `48.6111` edge `0.5001` maxDD `-0.1239`
- `news_risk_high->metal_24h` score `7.1636` n `36` status `ready` deltaP `53.125` edge `0.2428` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `6.6532` n `36` status `ready` deltaP `13.3681` edge `0.92` maxDD `-8.4921`
- `risk_on_high->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `news_risk_high->crypto_major_4h` score `4.4159` n `43` status `ready` deltaP `24.4576` edge `0.2975` maxDD `-6.0714`
- `news_risk_high->crypto_alt_4h` score `2.2048` n `43` status `ready` deltaP `10.9224` edge `0.3202` maxDD `-5.495`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
