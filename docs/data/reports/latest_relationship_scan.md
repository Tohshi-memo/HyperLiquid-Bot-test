# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T19:22:27.659911+00:00`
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

- `news_risk_high->unknown_24h` score `660.7835` n `51` status `ready` deltaP `3.2986` edge `55.0433` maxDD `0.0`
- `risk_on_high->unknown_24h` score `611.2175` n `54` status `ready` deltaP `3.2986` edge `50.9128` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `611.2175` n `54` status `ready` deltaP `3.2986` edge `50.9128` maxDD `0.0`
- `market_context_high->unknown_24h` score `478.5683` n `235` status `ready` deltaP `3.2986` edge `39.8587` maxDD `0.0`
- `risk_on_high->unknown_4h` score `180.186` n `54` status `ready` deltaP `5.6402` edge `14.9779` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `180.186` n `54` status `ready` deltaP `5.6402` edge `14.9779` maxDD `0.0`
- `news_risk_high->unknown_4h` score `113.6004` n `58` status `ready` deltaP `5.6402` edge `9.4291` maxDD `0.0`
- `market_context_high->unknown_4h` score `93.3651` n `245` status `ready` deltaP `1.5586` edge `7.7873` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `51.7544` n `58` status `ready` deltaP `-3.1644` edge `4.3555` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `35.8644` n `54` status `ready` deltaP `-7.8898` edge `3.0683` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `35.8644` n `54` status `ready` deltaP `-7.8898` edge `3.0683` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `23.7397` n `245` status `ready` deltaP `0.0165` edge `2.0052` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2912` n `51` status `ready` deltaP `45.3329` edge `0.3986` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4657` n `54` status `ready` deltaP `65.2777` edge `0.1169` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4657` n `54` status `ready` deltaP `65.2777` edge `0.1169` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9669` n `51` status `ready` deltaP `34.4362` edge `0.1421` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.0884` n `51` status `ready` deltaP `17.7798` edge `0.6807` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2312` n `54` status `ready` deltaP `18.9307` edge `0.0125` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2312` n `54` status `ready` deltaP `18.9307` edge `0.0125` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8197` n `58` status `ready` deltaP `12.1464` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
