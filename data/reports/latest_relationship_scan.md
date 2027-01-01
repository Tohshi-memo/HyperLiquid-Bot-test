# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T02:22:37.262615+00:00`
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

- `news_risk_high->unknown_24h` score `453.6525` n `83` status `ready` deltaP `0.5208` edge `37.8009` maxDD `0.0`
- `risk_on_high->unknown_24h` score `452.5497` n `54` status `ready` deltaP `0.5208` edge `37.709` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `452.5497` n `54` status `ready` deltaP `0.5208` edge `37.709` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.9005` n `235` status `ready` deltaP `0.5208` edge `26.6549` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.4954` n `54` status `ready` deltaP `5.7927` edge `14.336` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.4954` n `54` status `ready` deltaP `5.7927` edge `14.336` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1134` n `235` status `ready` deltaP `1.5374` edge `8.5998` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.3947` n `83` status `ready` deltaP `-7.3011` edge `5.4425` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6618` n `54` status `ready` deltaP `-6.5425` edge `2.4591` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6618` n `54` status `ready` deltaP `-6.5425` edge `2.4591` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.851` n `235` status `ready` deltaP `1.3377` edge `1.839` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.0161` n `54` status `ready` deltaP `60.243` edge `0.113` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.0161` n `54` status `ready` deltaP `60.243` edge `0.113` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.6915` n `83` status `ready` deltaP `3.3831` edge `0.3015` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.3309` n `83` status `ready` deltaP `37.4205` edge `0.0692` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3285` n `54` status `ready` deltaP `19.9977` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3285` n `54` status `ready` deltaP `19.9977` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8597` n `83` status `ready` deltaP `18.1439` edge `-0.0051` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.7277` n `83` status `ready` deltaP `15.3651` edge `0.196` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.6924` n `83` status `ready` deltaP `22.5088` edge `0.167` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
