# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T06:07:27.542141+00:00`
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

- `news_risk_high->unknown_24h` score `888.9258` n `32` status `ready` deltaP `3.4722` edge `74.054` maxDD `0.0`
- `risk_on_high->unknown_24h` score `706.5462` n `54` status `ready` deltaP `3.4722` edge `58.8557` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `706.5462` n `54` status `ready` deltaP `3.4722` edge `58.8557` maxDD `0.0`
- `market_context_high->unknown_24h` score `573.897` n `235` status `ready` deltaP `3.4722` edge `47.8016` maxDD `0.0`
- `risk_on_high->unknown_4h` score `229.0427` n `54` status `ready` deltaP `4.5732` edge `19.0564` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `229.0427` n `54` status `ready` deltaP `4.5732` edge `19.0564` maxDD `0.0`
- `news_risk_high->unknown_4h` score `169.5599` n `39` status `ready` deltaP `4.5732` edge `14.0995` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.2217` n `245` status `ready` deltaP `0.4916` edge `11.8658` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `85.5452` n `39` status `ready` deltaP `-7.6194` edge `7.2011` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `48.144` n `54` status `ready` deltaP `-8.1892` edge `4.0936` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.144` n `54` status `ready` deltaP `-8.1892` edge `4.0936` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.0194` n `245` status `ready` deltaP `-0.2829` edge `3.0305` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.8325` n `32` status `ready` deltaP `54.8611` edge `1.8703` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.5338` n `32` status `ready` deltaP `21.7014` edge `1.2909` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.6352` n `32` status `ready` deltaP `50.3472` edge `0.5605` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.9651` n `39` status `ready` deltaP `32.6337` edge `0.4722` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.8944` n `32` status `ready` deltaP `55.5556` edge `0.2875` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.7096` n `39` status `ready` deltaP `17.2765` edge `0.4229` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
