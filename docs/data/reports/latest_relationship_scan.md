# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T02:55:08.345298+00:00`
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

- `news_risk_high->unknown_24h` score `828.9241` n `35` status `ready` deltaP `3.6458` edge `69.0527` maxDD `0.0`
- `risk_on_high->unknown_24h` score `679.0261` n `54` status `ready` deltaP `3.6458` edge `56.5612` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `679.0261` n `54` status `ready` deltaP `3.6458` edge `56.5612` maxDD `0.0`
- `market_context_high->unknown_24h` score `546.3769` n `235` status `ready` deltaP `3.6458` edge `45.5071` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.6352` n `54` status `ready` deltaP `5.6402` edge `19.182` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.6352` n `54` status `ready` deltaP `5.6402` edge `19.182` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.8143` n `245` status `ready` deltaP `1.5586` edge `11.9914` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `140.022` n `42` status `ready` deltaP `5.6402` edge `11.6309` maxDD `0.0`
- `news_risk_high->unknown_1h` score `75.6661` n `42` status `ready` deltaP `-6.038` edge `6.3673` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.5912` n `54` status `ready` deltaP `-7.8898` edge `3.9622` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.5912` n `54` status `ready` deltaP `-7.8898` edge `3.9622` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.4665` n `245` status `ready` deltaP `0.0165` edge `2.8991` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `21.448` n `35` status `ready` deltaP `45.4217` edge `1.5508` maxDD `-4.3021`
- `news_risk_high->equity_24h` score `9.8519` n `35` status `ready` deltaP `48.626` edge `0.5067` maxDD `-0.1239`
- `news_risk_high->crypto_alt_24h` score `7.4953` n `35` status `ready` deltaP `15.2728` edge `0.9919` maxDD `-6.9557`
- `news_risk_high->metal_24h` score `7.2879` n `35` status `ready` deltaP `53.2986` edge `0.252` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `news_risk_high->crypto_major_4h` score `5.3238` n `42` status `ready` deltaP `26.2848` edge `0.3405` maxDD `-4.4335`
- `news_risk_high->crypto_alt_4h` score `2.5828` n `42` status `ready` deltaP `12.3621` edge `0.3455` maxDD `-4.7432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
