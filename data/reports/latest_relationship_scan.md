# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T16:22:40.792230+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11550`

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

- `risk_on_high->unknown_24h` score `803.4647` n `54` status `ready` deltaP `3.2986` edge `66.9334` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `803.4647` n `54` status `ready` deltaP `3.2986` edge `66.9334` maxDD `0.0`
- `market_context_high->unknown_24h` score `629.4983` n `239` status `ready` deltaP `3.2986` edge `52.4362` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.4119` n `54` status `ready` deltaP `3.3537` edge `19.5953` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.4119` n `54` status `ready` deltaP `3.3537` edge `19.5953` maxDD `0.0`
- `market_context_high->unknown_4h` score `159.894` n `239` status `ready` deltaP `0.0064` edge `13.3413` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `47.2996` n `54` status `ready` deltaP `-10.1353` edge `4.0362` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.2996` n `54` status `ready` deltaP `-10.1353` edge `4.0362` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.4046` n `239` status `ready` deltaP `-2.0771` edge `3.1579` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `15.3427` n `39` status `ready` deltaP `3.3537` edge `1.2562` maxDD `0.0`
- `news_risk_high->unknown_1h` score `7.9321` n `51` status `ready` deltaP `6.4224` edge `0.6233` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6171` n `54` status `ready` deltaP `66.8402` edge `0.1191` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6171` n `54` status `ready` deltaP `66.8402` edge `0.1191` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `2.9245` n `39` status `ready` deltaP `14.7124` edge `0.3671` maxDD `-4.2199`
- `risk_on_high->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.6126` n `39` status `ready` deltaP `11.0812` edge `0.2231` maxDD `-2.5514`
- `news_risk_high->crypto_major_4h` score `0.487` n `39` status `ready` deltaP `7.3249` edge `0.1606` maxDD `-8.4264`
- `news_risk_high->crypto_alt_1h` score `0.3938` n `51` status `ready` deltaP `3.54` edge `0.1075` maxDD `-3.782`
- `news_risk_high->crypto_major_1h` score `0.1764` n `51` status `ready` deltaP `6.399` edge `0.0826` maxDD `-5.8783`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
