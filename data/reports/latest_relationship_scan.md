# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T01:37:51.779680+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11547`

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

- `news_risk_high->unknown_24h` score `443.6361` n `83` status `ready` deltaP `0.5208` edge `36.9662` maxDD `0.0`
- `risk_on_high->unknown_24h` score `442.5333` n `54` status `ready` deltaP `0.5208` edge `36.8743` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `442.5333` n `54` status `ready` deltaP `0.5208` edge `36.8743` maxDD `0.0`
- `market_context_high->unknown_24h` score `309.8841` n `235` status `ready` deltaP `0.5208` edge `25.8202` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5908` n `54` status `ready` deltaP `6.25` edge `14.3409` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5908` n `54` status `ready` deltaP `6.25` edge `14.3409` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.2088` n `235` status `ready` deltaP `1.9947` edge `8.6047` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.4126` n `83` status `ready` deltaP `-7.1514` edge `5.443` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6798` n `54` status `ready` deltaP `-6.3928` edge `2.4596` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6798` n `54` status `ready` deltaP `-6.3928` edge `2.4596` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.869` n `235` status `ready` deltaP `1.4874` edge `1.8395` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9859` n `54` status `ready` deltaP `59.8958` edge `0.1128` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9859` n `54` status `ready` deltaP `59.8958` edge `0.1128` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.7869` n `83` status `ready` deltaP `3.8404` edge `0.3064` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.3957` n `83` status `ready` deltaP `37.4205` edge `0.0746` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3553` n `54` status `ready` deltaP `20.3026` edge `0.0137` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3553` n `54` status `ready` deltaP `20.3026` edge `0.0137` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8305` n `83` status `ready` deltaP `17.839` edge `-0.0055` maxDD `-0.5375`
- `news_risk_high->commodity_24h` score `0.7119` n `83` status `ready` deltaP `22.5088` edge `0.1695` maxDD `-3.596`
- `news_risk_high->crypto_alt_4h` score `0.7071` n `83` status `ready` deltaP `15.2126` edge `0.1953` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
