# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T07:07:25.771603+00:00`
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

- `news_risk_high->unknown_24h` score `902.0346` n `32` status `ready` deltaP `3.4722` edge `75.1464` maxDD `0.0`
- `risk_on_high->unknown_24h` score `719.655` n `54` status `ready` deltaP `3.4722` edge `59.9481` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `719.655` n `54` status `ready` deltaP `3.4722` edge `59.9481` maxDD `0.0`
- `market_context_high->unknown_24h` score `587.0058` n `235` status `ready` deltaP `3.4722` edge `48.894` maxDD `0.0`
- `risk_on_high->unknown_4h` score `228.6019` n `54` status `ready` deltaP `4.2683` edge `19.0217` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.6019` n `54` status `ready` deltaP `4.2683` edge `19.0217` maxDD `0.0`
- `news_risk_high->unknown_4h` score `169.1191` n `39` status `ready` deltaP `4.2683` edge `14.0648` maxDD `0.0`
- `market_context_high->unknown_4h` score `141.781` n `245` status `ready` deltaP `0.1867` edge `11.8311` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `75.6386` n `42` status `ready` deltaP `-6.7865` edge `6.37` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.8849` n `54` status `ready` deltaP `-8.6383` edge `4.075` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.8849` n `54` status `ready` deltaP `-8.6383` edge `4.075` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.7602` n `245` status `ready` deltaP `-0.732` edge `3.0119` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `27.2108` n `32` status `ready` deltaP `55.5556` edge `1.8972` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.8146` n `32` status `ready` deltaP `21.7014` edge `1.3143` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.89` n `32` status `ready` deltaP `51.0417` edge `0.5771` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `8.0569` n `39` status `ready` deltaP `33.091` edge `0.4768` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.9704` n `32` status `ready` deltaP `56.25` edge `0.2892` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.7182` n `39` status `ready` deltaP `17.2765` edge `0.424` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
