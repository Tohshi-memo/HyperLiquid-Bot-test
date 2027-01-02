# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T11:52:28.175458+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11104`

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

- `risk_on_high->unknown_24h` score `780.6426` n `54` status `ready` deltaP `3.4722` edge `65.0304` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `780.6426` n `54` status `ready` deltaP `3.4722` edge `65.0304` maxDD `0.0`
- `market_context_high->unknown_24h` score `596.6106` n `245` status `ready` deltaP `3.4722` edge `49.6944` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.8739` n `54` status `ready` deltaP `4.2683` edge `19.8777` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.8739` n `54` status `ready` deltaP `4.2683` edge `19.8777` maxDD `0.0`
- `market_context_high->unknown_4h` score `152.053` n `245` status `ready` deltaP `0.1867` edge `12.6871` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `73.9735` n `30` status `ready` deltaP `4.2683` edge `6.136` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.6038` n `54` status `ready` deltaP `-9.3868` edge `4.1399` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.6038` n `54` status `ready` deltaP `-9.3868` edge `4.1399` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.4791` n `245` status `ready` deltaP `-1.4805` edge `3.0768` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `16.7498` n `37` status `ready` deltaP `3.7263` edge `1.3779` maxDD `-0.2206`
- `news_risk_high->crypto_alt_4h` score `8.5893` n `30` status `ready` deltaP `27.7338` edge `0.5633` maxDD `-1.26`
- `news_risk_high->crypto_major_4h` score `7.1889` n `30` status `ready` deltaP `26.6667` edge `0.4473` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `1.7561` n `37` status `ready` deltaP `13.2101` edge `0.1925` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.4979` n `54` status `ready` deltaP `21.9794` edge `0.0144` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4979` n `54` status `ready` deltaP `21.9794` edge `0.0144` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.3328` n `30` status `ready` deltaP `19.8476` edge `0.0063` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `1.2616` n `37` status `ready` deltaP `4.8026` edge `0.188` maxDD `-1.9957`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
