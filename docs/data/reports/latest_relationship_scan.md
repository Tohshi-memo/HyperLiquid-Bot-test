# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T02:52:34.834403+00:00`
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

- `news_risk_high->unknown_24h` score `828.9217` n `35` status `ready` deltaP `3.6458` edge `69.0525` maxDD `0.0`
- `risk_on_high->unknown_24h` score `679.0237` n `54` status `ready` deltaP `3.6458` edge `56.561` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `679.0237` n `54` status `ready` deltaP `3.6458` edge `56.561` maxDD `0.0`
- `market_context_high->unknown_24h` score `546.3745` n `235` status `ready` deltaP `3.6458` edge `45.5069` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.634` n `54` status `ready` deltaP `5.6402` edge `19.1819` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.634` n `54` status `ready` deltaP `5.6402` edge `19.1819` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.8131` n `245` status `ready` deltaP `1.5586` edge `11.9913` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `140.0208` n `42` status `ready` deltaP `5.6402` edge `11.6308` maxDD `0.0`
- `news_risk_high->unknown_1h` score `75.6649` n `42` status `ready` deltaP `-6.038` edge `6.3672` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.59` n `54` status `ready` deltaP `-7.8898` edge `3.9621` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.59` n `54` status `ready` deltaP `-7.8898` edge `3.9621` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.4653` n `245` status `ready` deltaP `0.0165` edge `2.899` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `21.4492` n `35` status `ready` deltaP `45.4217` edge `1.5509` maxDD `-4.3021`
- `news_risk_high->equity_24h` score `9.8519` n `35` status `ready` deltaP `48.626` edge `0.5067` maxDD `-0.1239`
- `news_risk_high->crypto_alt_24h` score `7.4953` n `35` status `ready` deltaP `15.2728` edge `0.9919` maxDD `-6.9557`
- `news_risk_high->metal_24h` score `7.2891` n `35` status `ready` deltaP `53.2986` edge `0.2521` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `news_risk_high->crypto_major_4h` score `5.3238` n `42` status `ready` deltaP `26.2848` edge `0.3405` maxDD `-4.4335`
- `news_risk_high->crypto_alt_4h` score `2.5828` n `42` status `ready` deltaP `12.3621` edge `0.3455` maxDD `-4.7432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
