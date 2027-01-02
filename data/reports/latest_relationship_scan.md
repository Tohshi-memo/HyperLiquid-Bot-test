# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T07:22:37.553347+00:00`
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

- `news_risk_high->unknown_24h` score `895.083` n `31` status `ready` deltaP `3.4722` edge `74.5671` maxDD `0.0`
- `risk_on_high->unknown_24h` score `722.955` n `54` status `ready` deltaP `3.4722` edge `60.2231` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `722.955` n `54` status `ready` deltaP `3.4722` edge `60.2231` maxDD `0.0`
- `market_context_high->unknown_24h` score `590.3058` n `235` status `ready` deltaP `3.4722` edge `49.169` maxDD `0.0`
- `risk_on_high->unknown_4h` score `228.7663` n `54` status `ready` deltaP `4.2683` edge `19.0354` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.7663` n `54` status `ready` deltaP `4.2683` edge `19.0354` maxDD `0.0`
- `news_risk_high->unknown_4h` score `178.5343` n `38` status `ready` deltaP `4.2683` edge `14.8494` maxDD `0.0`
- `market_context_high->unknown_4h` score `141.9454` n `245` status `ready` deltaP `0.1867` edge `11.8448` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `75.7802` n `42` status `ready` deltaP `-6.7865` edge `6.3818` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.8753` n `54` status `ready` deltaP `-8.6383` edge `4.0742` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.8753` n `54` status `ready` deltaP `-8.6383` edge `4.0742` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.7506` n `245` status `ready` deltaP `-0.732` edge `3.0111` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `27.7767` n `31` status `ready` deltaP `55.7292` edge `1.9432` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `17.8811` n `31` status `ready` deltaP `24.1208` edge `1.3761` maxDD `-1.4115`
- `news_risk_high->equity_24h` score `10.9405` n `31` status `ready` deltaP `51.0137` edge `0.5815` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `8.1423` n `38` status `ready` deltaP `32.8385` edge `0.4856` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `8.1031` n `31` status `ready` deltaP `56.4236` edge `0.2991` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `4.139` n `38` status `ready` deltaP `19.0309` edge `0.4524` maxDD `-2.2236`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
