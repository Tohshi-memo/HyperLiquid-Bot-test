# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T18:52:34.251267+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11284`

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

- `news_risk_high->unknown_24h` score `656.0015` n `51` status `ready` deltaP `3.2986` edge `54.6448` maxDD `0.0`
- `risk_on_high->unknown_24h` score `606.4355` n `54` status `ready` deltaP `3.2986` edge `50.5143` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `606.4355` n `54` status `ready` deltaP `3.2986` edge `50.5143` maxDD `0.0`
- `market_context_high->unknown_24h` score `473.7863` n `235` status `ready` deltaP `3.2986` edge `39.4602` maxDD `0.0`
- `risk_on_high->unknown_4h` score `177.3012` n `54` status `ready` deltaP `5.6402` edge `14.7375` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `177.3012` n `54` status `ready` deltaP `5.6402` edge `14.7375` maxDD `0.0`
- `news_risk_high->unknown_4h` score `110.7156` n `58` status `ready` deltaP `5.6402` edge `9.1887` maxDD `0.0`
- `market_context_high->unknown_4h` score `90.4803` n `245` status `ready` deltaP `1.5586` edge `7.5469` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `52.2596` n `58` status `ready` deltaP `-3.1644` edge `4.3976` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.3696` n `54` status `ready` deltaP `-7.8898` edge `3.1104` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.3696` n `54` status `ready` deltaP `-7.8898` edge `3.1104` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.2449` n `245` status `ready` deltaP `0.0165` edge `2.0473` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.3478` n `51` status `ready` deltaP `45.6801` edge `0.401` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4645` n `54` status `ready` deltaP `65.2777` edge `0.1168` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4645` n `54` status `ready` deltaP `65.2777` edge `0.1168` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9645` n `51` status `ready` deltaP `34.4362` edge `0.1419` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.1294` n `51` status `ready` deltaP `17.9534` edge `0.6848` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2324` n `54` status `ready` deltaP `18.9307` edge `0.0126` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2324` n `54` status `ready` deltaP `18.9307` edge `0.0126` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8077` n `58` status `ready` deltaP `11.9967` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
