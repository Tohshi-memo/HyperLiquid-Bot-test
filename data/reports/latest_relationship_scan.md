# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T21:37:55.371394+00:00`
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

- `news_risk_high->unknown_24h` score `682.5997` n `51` status `ready` deltaP `3.6458` edge `56.859` maxDD `0.0`
- `risk_on_high->unknown_24h` score `633.0337` n `54` status `ready` deltaP `3.6458` edge `52.7285` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `633.0337` n `54` status `ready` deltaP `3.6458` edge `52.7285` maxDD `0.0`
- `market_context_high->unknown_24h` score `500.3845` n `235` status `ready` deltaP `3.6458` edge `41.6744` maxDD `0.0`
- `risk_on_high->unknown_4h` score `204.5112` n `54` status `ready` deltaP `5.6402` edge `17.005` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `204.5112` n `54` status `ready` deltaP `5.6402` edge `17.005` maxDD `0.0`
- `news_risk_high->unknown_4h` score `137.9256` n `58` status `ready` deltaP `5.6402` edge `11.4562` maxDD `0.0`
- `market_context_high->unknown_4h` score `117.6903` n `245` status `ready` deltaP `1.5586` edge `9.8144` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `56.5352` n `58` status `ready` deltaP `-3.1644` edge `4.7539` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `40.6452` n `54` status `ready` deltaP `-7.8898` edge `3.4667` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `40.6452` n `54` status `ready` deltaP `-7.8898` edge `3.4667` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `28.5205` n `245` status `ready` deltaP `0.0165` edge `2.4036` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2732` n `51` status `ready` deltaP `45.3329` edge `0.3971` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4681` n `54` status `ready` deltaP `65.2777` edge `0.1171` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4681` n `54` status `ready` deltaP `65.2777` edge `0.1171` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9753` n `51` status `ready` deltaP `34.4362` edge `0.1428` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.9609` n `51` status `ready` deltaP `16.7382` edge `0.6713` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2726` n `54` status `ready` deltaP `19.388` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2726` n `54` status `ready` deltaP `19.388` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8712` n `58` status `ready` deltaP `12.7452` edge `0.0047` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
