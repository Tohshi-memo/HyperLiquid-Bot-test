# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T02:07:44.636340+00:00`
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

- `news_risk_high->unknown_24h` score `450.3141` n `83` status `ready` deltaP `0.5208` edge `37.5227` maxDD `0.0`
- `risk_on_high->unknown_24h` score `449.2113` n `54` status `ready` deltaP `0.5208` edge `37.4308` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `449.2113` n `54` status `ready` deltaP `0.5208` edge `37.4308` maxDD `0.0`
- `market_context_high->unknown_24h` score `316.5621` n `235` status `ready` deltaP `0.5208` edge `26.3767` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5196` n `54` status `ready` deltaP `5.9451` edge `14.337` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5196` n `54` status `ready` deltaP `5.9451` edge `14.337` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1376` n `235` status `ready` deltaP `1.6898` edge `8.6008` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.4079` n `83` status `ready` deltaP `-7.3011` edge `5.4436` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.675` n `54` status `ready` deltaP `-6.5425` edge `2.4602` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.675` n `54` status `ready` deltaP `-6.5425` edge `2.4602` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.8642` n `235` status `ready` deltaP `1.3377` edge `1.8401` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.001` n `54` status `ready` deltaP `60.0694` edge `0.1129` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.001` n `54` status `ready` deltaP `60.0694` edge `0.1129` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.7157` n `83` status `ready` deltaP `3.5355` edge `0.3025` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.3525` n `83` status `ready` deltaP `37.4205` edge `0.071` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3297` n `54` status `ready` deltaP `19.9977` edge `0.0136` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3297` n `54` status `ready` deltaP `19.9977` edge `0.0136` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8463` n `83` status `ready` deltaP `17.9915` edge `-0.0052` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.7083` n `83` status `ready` deltaP `15.2126` edge `0.1954` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.6987` n `83` status `ready` deltaP `22.5088` edge `0.1678` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
