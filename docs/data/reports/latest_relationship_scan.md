# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T07:52:33.743949+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11024`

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

- `risk_on_high->unknown_24h` score `729.4926` n `54` status `ready` deltaP `3.4722` edge `60.7679` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `729.4926` n `54` status `ready` deltaP `3.4722` edge `60.7679` maxDD `0.0`
- `market_context_high->unknown_24h` score `596.8434` n `235` status `ready` deltaP `3.4722` edge `49.7138` maxDD `0.0`
- `risk_on_high->unknown_4h` score `233.1367` n `54` status `ready` deltaP `4.2683` edge `19.3996` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `233.1367` n `54` status `ready` deltaP `4.2683` edge `19.3996` maxDD `0.0`
- `market_context_high->unknown_4h` score `146.3158` n `245` status `ready` deltaP `0.1867` edge `12.209` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `118.2487` n `36` status `ready` deltaP `4.2683` edge `9.8256` maxDD `0.0`
- `risk_on_high->unknown_1h` score `49.8937` n `54` status `ready` deltaP `-8.6383` edge `4.2424` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `49.8937` n `54` status `ready` deltaP `-8.6383` edge `4.2424` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `45.6986` n `42` status `ready` deltaP `-6.7865` edge `3.875` maxDD `-0.7229`
- `market_context_high->unknown_1h` score `37.769` n `245` status `ready` deltaP `-0.732` edge `3.1793` maxDD `-1.1601`
- `news_risk_high->crypto_major_4h` score `8.0233` n `36` status `ready` deltaP `32.2662` edge `0.4795` maxDD `-0.7467`
- `news_risk_high->crypto_alt_4h` score `7.3409` n `36` status `ready` deltaP `22.832` edge `0.4944` maxDD `-1.4567`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->metal_4h` score `2.7923` n `36` status `ready` deltaP `37.2121` edge `0.008` maxDD `-0.5375`
- `news_risk_high->equity_4h` score `2.6932` n `36` status `ready` deltaP `19.021` edge `0.1343` maxDD `-0.6008`
- `news_risk_high->crypto_major_1h` score `2.6665` n `42` status `ready` deltaP `10.8711` edge `0.1828` maxDD `-1.3117`
- `risk_on_high->fx_4h` score `1.4467` n `54` status `ready` deltaP `21.3697` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4467` n `54` status `ready` deltaP `21.3697` edge `0.0142` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
