# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T08:37:45.980090+00:00`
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

- `risk_on_high->unknown_24h` score `739.233` n `54` status `ready` deltaP `3.4722` edge `61.5796` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `739.233` n `54` status `ready` deltaP `3.4722` edge `61.5796` maxDD `0.0`
- `market_context_high->unknown_24h` score `606.5838` n `235` status `ready` deltaP `3.4722` edge `50.5255` maxDD `0.0`
- `risk_on_high->unknown_4h` score `237.9307` n `54` status `ready` deltaP `4.2683` edge `19.7991` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `237.9307` n `54` status `ready` deltaP `4.2683` edge `19.7991` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.1098` n `245` status `ready` deltaP `0.1867` edge `12.6085` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `61.0003` n `33` status `ready` deltaP `4.2683` edge `5.0549` maxDD `0.0`
- `risk_on_high->unknown_1h` score `51.6109` n `54` status `ready` deltaP `-8.788` edge `4.3865` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `51.6109` n `54` status `ready` deltaP `-8.788` edge `4.3865` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `39.4862` n `245` status `ready` deltaP `-0.8817` edge `3.3234` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `20.1047` n `42` status `ready` deltaP `-4.5552` edge `1.7273` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `8.6553` n `33` status `ready` deltaP `29.3977` edge `0.5518` maxDD `-0.7876`
- `news_risk_high->crypto_major_4h` score `8.0923` n `33` status `ready` deltaP `31.2084` edge `0.4923` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->equity_4h` score `2.9176` n `33` status `ready` deltaP `19.831` edge `0.1476` maxDD `-0.6008`
- `news_risk_high->metal_4h` score `2.7347` n `33` status `ready` deltaP `36.5068` edge `0.0079` maxDD `-0.5375`
- `news_risk_high->crypto_major_1h` score `1.7567` n `42` status `ready` deltaP `6.4086` edge `0.1591` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.4101` n `54` status `ready` deltaP `20.9124` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4101` n `54` status `ready` deltaP `20.9124` edge `0.0142` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
