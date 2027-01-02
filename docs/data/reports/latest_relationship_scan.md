# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T17:52:26.700757+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11422`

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

- `risk_on_high->unknown_24h` score `815.4155` n `54` status `ready` deltaP `3.2986` edge `67.9293` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `815.4155` n `54` status `ready` deltaP `3.2986` edge `67.9293` maxDD `0.0`
- `market_context_high->unknown_24h` score `637.2911` n `236` status `ready` deltaP `3.2986` edge `53.0856` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.2091` n `54` status `ready` deltaP `3.3537` edge `19.5784` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.2091` n `54` status `ready` deltaP `3.3537` edge `19.5784` maxDD `0.0`
- `market_context_high->unknown_4h` score `165.3206` n `236` status `ready` deltaP `-0.0361` edge `13.7938` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `45.0304` n `54` status `ready` deltaP `-10.4347` edge `3.8491` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `45.0304` n `54` status `ready` deltaP `-10.4347` edge `3.8491` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.746` n `236` status `ready` deltaP `-2.5094` edge `3.1059` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `21.5482` n `57` status `ready` deltaP `6.3294` edge `1.7586` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6195` n `54` status `ready` deltaP `66.8402` edge `0.1193` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6195` n `54` status `ready` deltaP `66.8402` edge `0.1193` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `1.9393` n `45` status `ready` deltaP `11.0671` edge `0.3058` maxDD `-6.143`
- `risk_on_high->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.0565` n `45` status `ready` deltaP `3.7906` edge `0.153` maxDD `-2.5514`
- `news_risk_high->crypto_alt_1h` score `1.0095` n `57` status `ready` deltaP `4.6854` edge `0.1335` maxDD `-3.782`
- `news_risk_high->crypto_major_1h` score `0.4748` n `57` status `ready` deltaP `7.338` edge `0.1146` maxDD `-5.8783`
- `news_risk_high->metal_1h` score `0.1399` n `57` status `ready` deltaP `5.7753` edge `0.0143` maxDD `-0.4562`
- `risk_on_high->fx_1h` score `0.1148` n `54` status `ready` deltaP `8.7935` edge `0.0035` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
