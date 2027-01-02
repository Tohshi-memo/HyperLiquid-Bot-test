# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T16:07:33.706348+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11522`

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

- `risk_on_high->unknown_24h` score `799.2815` n `54` status `ready` deltaP `3.2986` edge `66.5848` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `799.2815` n `54` status `ready` deltaP `3.2986` edge `66.5848` maxDD `0.0`
- `market_context_high->unknown_24h` score `630.2879` n `240` status `ready` deltaP `3.2986` edge `52.502` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.4347` n `54` status `ready` deltaP `3.3537` edge `19.5972` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.4347` n `54` status `ready` deltaP `3.3537` edge `19.5972` maxDD `0.0`
- `market_context_high->unknown_4h` score `158.1599` n `240` status `ready` deltaP `0.0204` edge `13.1967` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `47.3692` n `54` status `ready` deltaP `-10.1353` edge `4.042` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.3692` n `54` status `ready` deltaP `-10.1353` edge `4.042` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.2425` n `240` status `ready` deltaP `-2.0335` edge `3.1441` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `22.2463` n `38` status `ready` deltaP `3.3537` edge `1.8315` maxDD `0.0`
- `news_risk_high->unknown_1h` score `7.5797` n `50` status `ready` deltaP `6.3832` edge `0.5942` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6171` n `54` status `ready` deltaP `66.8402` edge `0.1191` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6171` n `54` status `ready` deltaP `66.8402` edge `0.1191` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.2681` n `38` status `ready` deltaP `16.2468` edge `0.3891` maxDD `-3.6078`
- `news_risk_high->commodity_4h` score `1.7576` n `38` status `ready` deltaP `12.5481` edge `0.2319` maxDD `-2.5514`
- `risk_on_high->fx_4h` score `1.6782` n `54` status `ready` deltaP `24.1136` edge `0.0152` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6782` n `54` status `ready` deltaP `24.1136` edge `0.0152` maxDD `-0.2218`
- `news_risk_high->crypto_major_4h` score `0.9051` n `38` status `ready` deltaP `8.6569` edge `0.1877` maxDD `-7.3502`
- `news_risk_high->crypto_alt_1h` score `0.3316` n `50` status `ready` deltaP `2.7485` edge `0.1048` maxDD `-3.782`
- `news_risk_high->commodity_1h` score `0.1825` n `50` status `ready` deltaP `5.2515` edge `0.044` maxDD `-1.1156`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
