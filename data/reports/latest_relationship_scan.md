# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T06:22:26.342135+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11032`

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

- `news_risk_high->unknown_24h` score `892.1754` n `32` status `ready` deltaP `3.4722` edge `74.3248` maxDD `0.0`
- `risk_on_high->unknown_24h` score `709.7958` n `54` status `ready` deltaP `3.4722` edge `59.1265` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `709.7958` n `54` status `ready` deltaP `3.4722` edge `59.1265` maxDD `0.0`
- `market_context_high->unknown_24h` score `577.1466` n `235` status `ready` deltaP `3.4722` edge `48.0724` maxDD `0.0`
- `risk_on_high->unknown_4h` score `228.9753` n `54` status `ready` deltaP `4.4207` edge `19.0518` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.9753` n `54` status `ready` deltaP `4.4207` edge `19.0518` maxDD `0.0`
- `news_risk_high->unknown_4h` score `169.4925` n `39` status `ready` deltaP `4.4207` edge `14.0949` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.1543` n `245` status `ready` deltaP `0.3391` edge `11.8612` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `85.5116` n `39` status `ready` deltaP `-7.7691` edge `7.1993` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `48.1105` n `54` status `ready` deltaP `-8.3389` edge `4.0918` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.1105` n `54` status `ready` deltaP `-8.3389` edge `4.0918` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.9858` n `245` status `ready` deltaP `-0.4326` edge `3.0287` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.9244` n `32` status `ready` deltaP `55.0347` edge `1.8768` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.5938` n `32` status `ready` deltaP `21.7014` edge `1.2959` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.6983` n `32` status `ready` deltaP `50.5208` edge `0.5646` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.9977` n `39` status `ready` deltaP `32.7861` edge `0.4739` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.9131` n `32` status `ready` deltaP `55.7292` edge `0.2879` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.715` n `39` status `ready` deltaP `17.2765` edge `0.4236` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
