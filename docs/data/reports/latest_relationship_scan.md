# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T08:07:34.481046+00:00`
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

- `risk_on_high->unknown_24h` score `732.7926` n `54` status `ready` deltaP `3.4722` edge `61.0429` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `732.7926` n `54` status `ready` deltaP `3.4722` edge `61.0429` maxDD `0.0`
- `market_context_high->unknown_24h` score `600.1434` n `235` status `ready` deltaP `3.4722` edge `49.9888` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.5499` n `54` status `ready` deltaP `4.2683` edge `19.6007` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.5499` n `54` status `ready` deltaP `4.2683` edge `19.6007` maxDD `0.0`
- `market_context_high->unknown_4h` score `148.729` n `245` status `ready` deltaP `0.1867` edge `12.4101` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `86.2435` n `35` status `ready` deltaP `4.2683` edge `7.1585` maxDD `0.0`
- `risk_on_high->unknown_1h` score `49.7665` n `54` status `ready` deltaP `-8.6383` edge `4.2318` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `49.7665` n `54` status `ready` deltaP `-8.6383` edge `4.2318` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `47.5826` n `42` status `ready` deltaP `-6.7865` edge `4.032` maxDD `-0.7229`
- `market_context_high->unknown_1h` score `37.6418` n `245` status `ready` deltaP `-0.732` edge `3.1687` maxDD `-1.1601`
- `news_risk_high->crypto_major_4h` score `8.031` n `35` status `ready` deltaP `31.9425` edge `0.4823` maxDD `-0.7467`
- `news_risk_high->crypto_alt_4h` score `7.8175` n `35` status `ready` deltaP `24.8955` edge `0.5159` maxDD `-1.0999`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->metal_4h` score `2.7657` n `35` status `ready` deltaP `36.8946` edge `0.0079` maxDD `-0.5375`
- `news_risk_high->equity_4h` score `2.6887` n `35` status `ready` deltaP `18.3798` edge `0.1382` maxDD `-0.6008`
- `news_risk_high->crypto_major_1h` score `2.3041` n `42` status `ready` deltaP `8.6399` edge `0.1749` maxDD `-1.5725`
- `risk_on_high->fx_4h` score `1.4345` n `54` status `ready` deltaP `21.2172` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4345` n `54` status `ready` deltaP `21.2172` edge `0.0142` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
