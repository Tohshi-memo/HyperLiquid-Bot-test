# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T08:22:28.792355+00:00`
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

- `risk_on_high->unknown_24h` score `736.1046` n `54` status `ready` deltaP `3.4722` edge `61.3189` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `736.1046` n `54` status `ready` deltaP `3.4722` edge `61.3189` maxDD `0.0`
- `market_context_high->unknown_24h` score `603.4554` n `235` status `ready` deltaP `3.4722` edge `50.2648` maxDD `0.0`
- `risk_on_high->unknown_4h` score `237.9583` n `54` status `ready` deltaP `4.2683` edge `19.8014` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `237.9583` n `54` status `ready` deltaP `4.2683` edge `19.8014` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.1374` n `245` status `ready` deltaP `0.1867` edge `12.6108` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `52.3855` n `34` status `ready` deltaP `4.2683` edge `4.337` maxDD `0.0`
- `risk_on_high->unknown_1h` score `49.6681` n `54` status `ready` deltaP `-8.788` edge `4.2246` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `49.6681` n `54` status `ready` deltaP `-8.788` edge `4.2246` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `49.0487` n `42` status `ready` deltaP `-4.5552` edge `4.1393` maxDD `-0.7229`
- `market_context_high->unknown_1h` score `37.5434` n `245` status `ready` deltaP `-0.8817` edge `3.1615` maxDD `-1.1601`
- `news_risk_high->crypto_alt_4h` score `8.2086` n `34` status `ready` deltaP `27.0804` edge `0.5324` maxDD `-0.9773`
- `news_risk_high->crypto_major_4h` score `8.0269` n `34` status `ready` deltaP `31.5907` edge `0.4843` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->metal_4h` score `2.7498` n `34` status `ready` deltaP `36.7109` edge `0.0078` maxDD `-0.5375`
- `news_risk_high->equity_4h` score `2.6816` n `34` status `ready` deltaP `17.6919` edge `0.1422` maxDD `-0.6008`
- `news_risk_high->crypto_major_1h` score `1.8669` n `42` status `ready` deltaP `6.4086` edge `0.1621` maxDD `-1.9396`
- `risk_on_high->fx_4h` score `1.4223` n `54` status `ready` deltaP `21.0648` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4223` n `54` status `ready` deltaP `21.0648` edge `0.0142` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
