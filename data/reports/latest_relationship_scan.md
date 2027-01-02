# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T09:22:49.273573+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10952`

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

- `risk_on_high->unknown_24h` score `748.869` n `54` status `ready` deltaP `3.4722` edge `62.3826` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `748.869` n `54` status `ready` deltaP `3.4722` edge `62.3826` maxDD `0.0`
- `market_context_high->unknown_24h` score `616.2198` n `235` status `ready` deltaP `3.4722` edge `51.3285` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.1875` n `54` status `ready` deltaP `4.2683` edge `19.8205` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.1875` n `54` status `ready` deltaP `4.2683` edge `19.8205` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.3666` n `245` status `ready` deltaP `0.1867` edge `12.6299` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `88.3003` n `30` status `ready` deltaP `4.2683` edge `7.3299` maxDD `0.0`
- `risk_on_high->unknown_1h` score `51.4514` n `54` status `ready` deltaP `-9.2371` edge `4.3762` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `51.4514` n `54` status `ready` deltaP `-9.2371` edge `4.3762` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `39.3267` n `245` status `ready` deltaP `-1.3308` edge `3.3131` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `28.1273` n `40` status `ready` deltaP `1.7814` edge `2.3536` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `9.8898` n `30` status `ready` deltaP `34.0955` edge `0.6102` maxDD `-0.4015`
- `news_risk_high->crypto_major_4h` score `8.2966` n `30` status `ready` deltaP `29.8476` edge `0.5184` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->equity_4h` score `3.1416` n `30` status `ready` deltaP `20.7418` edge `0.1602` maxDD `-0.6008`
- `news_risk_high->metal_4h` score `2.6803` n `30` status `ready` deltaP `35.7521` edge `0.0084` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`
- `news_risk_high->crypto_major_1h` score `1.0461` n `40` status `ready` deltaP `4.1467` edge `0.1619` maxDD `-2.101`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
