# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T07:37:25.414155+00:00`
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

- `news_risk_high->unknown_24h` score `887.3598` n `30` status `ready` deltaP `3.4722` edge `73.9235` maxDD `0.0`
- `risk_on_high->unknown_24h` score `726.2358` n `54` status `ready` deltaP `3.4722` edge `60.4965` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `726.2358` n `54` status `ready` deltaP `3.4722` edge `60.4965` maxDD `0.0`
- `market_context_high->unknown_24h` score `593.5866` n `235` status `ready` deltaP `3.4722` edge `49.4424` maxDD `0.0`
- `risk_on_high->unknown_4h` score `231.1951` n `54` status `ready` deltaP `4.2683` edge `19.2378` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `231.1951` n `54` status `ready` deltaP `4.2683` edge `19.2378` maxDD `0.0`
- `news_risk_high->unknown_4h` score `149.4907` n `37` status `ready` deltaP `4.2683` edge `12.4291` maxDD `0.0`
- `market_context_high->unknown_4h` score `144.3742` n `245` status `ready` deltaP `0.1867` edge `12.0472` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `77.6642` n `42` status `ready` deltaP `-6.7865` edge `6.5388` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.7493` n `54` status `ready` deltaP `-8.6383` edge `4.0637` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7493` n `54` status `ready` deltaP `-8.6383` edge `4.0637` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.6246` n `245` status `ready` deltaP `-0.732` edge `3.0006` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `28.3606` n `30` status `ready` deltaP `55.9028` edge `1.9907` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `18.9791` n `30` status `ready` deltaP `26.7014` edge `1.4401` maxDD `-0.9211`
- `news_risk_high->equity_24h` score `10.9864` n `30` status `ready` deltaP `50.9722` edge `0.5856` maxDD `-0.1239`
- `news_risk_high->metal_24h` score `8.2466` n `30` status `ready` deltaP `56.5972` edge `0.3099` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `8.1323` n `37` status `ready` deltaP `32.5643` edge `0.4866` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `4.5073` n `37` status `ready` deltaP `20.8801` edge `0.4765` maxDD `-1.694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
