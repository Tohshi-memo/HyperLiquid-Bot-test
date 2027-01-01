# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T01:52:29.379406+00:00`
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

- `news_risk_high->unknown_24h` score `446.9817` n `83` status `ready` deltaP `0.5208` edge `37.245` maxDD `0.0`
- `risk_on_high->unknown_24h` score `445.8789` n `54` status `ready` deltaP `0.5208` edge `37.1531` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `445.8789` n `54` status `ready` deltaP `0.5208` edge `37.1531` maxDD `0.0`
- `market_context_high->unknown_24h` score `313.2297` n `235` status `ready` deltaP `0.5208` edge `26.099` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5558` n `54` status `ready` deltaP `6.0976` edge `14.339` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5558` n `54` status `ready` deltaP `6.0976` edge `14.339` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1738` n `235` status `ready` deltaP `1.8423` edge `8.6028` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.3911` n `83` status `ready` deltaP `-7.3011` edge `5.4422` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6582` n `54` status `ready` deltaP `-6.5425` edge `2.4588` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6582` n `54` status `ready` deltaP `-6.5425` edge `2.4588` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.8474` n `235` status `ready` deltaP `1.3377` edge `1.8387` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9871` n `54` status `ready` deltaP `59.8958` edge `0.1129` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9871` n `54` status `ready` deltaP `59.8958` edge `0.1129` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.7519` n `83` status `ready` deltaP `3.688` edge `0.3045` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.3741` n `83` status `ready` deltaP `37.4205` edge `0.0728` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3419` n `54` status `ready` deltaP `20.1502` edge `0.0136` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3419` n `54` status `ready` deltaP `20.1502` edge `0.0136` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8451` n `83` status `ready` deltaP `17.9915` edge `-0.0053` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.7217` n `83` status `ready` deltaP `15.3651` edge `0.1955` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.7049` n `83` status `ready` deltaP `22.5088` edge `0.1686` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
