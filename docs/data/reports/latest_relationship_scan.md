# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T02:52:28.677698+00:00`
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

- `news_risk_high->unknown_24h` score `460.3713` n `83` status `ready` deltaP `0.5208` edge `38.3608` maxDD `0.0`
- `risk_on_high->unknown_24h` score `459.2685` n `54` status `ready` deltaP `0.5208` edge `38.2689` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `459.2685` n `54` status `ready` deltaP `0.5208` edge `38.2689` maxDD `0.0`
- `market_context_high->unknown_24h` score `326.6193` n `235` status `ready` deltaP `0.5208` edge `27.2148` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5048` n `54` status `ready` deltaP `5.6402` edge `14.3378` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5048` n `54` status `ready` deltaP `5.6402` edge `14.3378` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1228` n `235` status `ready` deltaP `1.3849` edge `8.6016` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.3347` n `83` status `ready` deltaP `-7.6005` edge `5.4395` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6018` n `54` status `ready` deltaP `-6.8419` edge `2.4561` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6018` n `54` status `ready` deltaP `-6.8419` edge `2.4561` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.791` n `235` status `ready` deltaP `1.0383` edge `1.836` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.0451` n `54` status `ready` deltaP `60.5902` edge `0.1131` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.0451` n `54` status `ready` deltaP `60.5902` edge `0.1131` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.7009` n `83` status `ready` deltaP `3.2306` edge `0.3033` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.3033` n `83` status `ready` deltaP `37.4205` edge `0.0669` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.303` n `54` status `ready` deltaP `19.6928` edge `0.0134` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.303` n `54` status `ready` deltaP `19.6928` edge `0.0134` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8877` n `83` status `ready` deltaP `18.4488` edge `-0.0048` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.7397` n `83` status `ready` deltaP `15.3651` edge `0.197` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.6807` n `83` status `ready` deltaP `22.5088` edge `0.1655` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
