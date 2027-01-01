# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T21:52:33.786446+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11141`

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

- `news_risk_high->unknown_24h` score `685.0261` n `51` status `ready` deltaP `3.6458` edge `57.0612` maxDD `0.0`
- `risk_on_high->unknown_24h` score `635.4601` n `54` status `ready` deltaP `3.6458` edge `52.9307` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `635.4601` n `54` status `ready` deltaP `3.6458` edge `52.9307` maxDD `0.0`
- `market_context_high->unknown_24h` score `502.8109` n `235` status `ready` deltaP `3.6458` edge `41.8766` maxDD `0.0`
- `risk_on_high->unknown_4h` score `207.2376` n `54` status `ready` deltaP `5.6402` edge `17.2322` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `207.2376` n `54` status `ready` deltaP `5.6402` edge `17.2322` maxDD `0.0`
- `news_risk_high->unknown_4h` score `140.652` n `58` status `ready` deltaP `5.6402` edge `11.6834` maxDD `0.0`
- `market_context_high->unknown_4h` score `120.4167` n `245` status `ready` deltaP `1.5586` edge `10.0416` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `57.9812` n `58` status `ready` deltaP `-3.1644` edge `4.8744` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `42.0912` n `54` status `ready` deltaP `-7.8898` edge `3.5872` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `42.0912` n `54` status `ready` deltaP `-7.8898` edge `3.5872` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.9665` n `245` status `ready` deltaP `0.0165` edge `2.5241` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2979` n `51` status `ready` deltaP `45.5065` edge `0.398` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4681` n `54` status `ready` deltaP `65.2777` edge `0.1171` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4681` n `54` status `ready` deltaP `65.2777` edge `0.1171` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9777` n `51` status `ready` deltaP `34.4362` edge `0.143` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.9781` n `51` status `ready` deltaP `16.7382` edge `0.6735` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.286` n `54` status `ready` deltaP `19.5404` edge `0.013` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.286` n `54` status `ready` deltaP `19.5404` edge `0.013` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8832` n `58` status `ready` deltaP `12.8949` edge `0.0047` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
