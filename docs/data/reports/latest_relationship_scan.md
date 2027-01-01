# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T00:07:26.519041+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12177`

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

- `news_risk_high->unknown_24h` score `425.3601` n `83` status `ready` deltaP `0.5208` edge `35.4432` maxDD `0.0`
- `risk_on_high->unknown_24h` score `424.2573` n `54` status `ready` deltaP `0.5208` edge `35.3513` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `424.2573` n `54` status `ready` deltaP `0.5208` edge `35.3513` maxDD `0.0`
- `market_context_high->unknown_24h` score `291.6081` n `235` status `ready` deltaP `0.5208` edge `24.2972` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.464` n `54` status `ready` deltaP `6.5549` edge `14.3283` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.464` n `54` status `ready` deltaP `6.5549` edge `14.3283` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.082` n `235` status `ready` deltaP `2.2996` edge `8.5921` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.2986` n `83` status `ready` deltaP `-7.0017` edge `5.4325` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.5657` n `54` status `ready` deltaP `-6.2431` edge `2.4491` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.5657` n `54` status `ready` deltaP `-6.2431` edge `2.4491` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.755` n `235` status `ready` deltaP `1.6371` edge `1.829` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9763` n `54` status `ready` deltaP `59.8958` edge `0.112` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9763` n `54` status `ready` deltaP `59.8958` edge `0.112` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.6601` n `83` status `ready` deltaP `4.1453` edge `0.2938` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.5457` n `83` status `ready` deltaP `37.4205` edge `0.0871` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.4333` n `54` status `ready` deltaP `21.2172` edge `0.0141` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4333` n `54` status `ready` deltaP `21.2172` edge `0.0141` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8269` n `83` status `ready` deltaP `17.839` edge `-0.0058` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.8137` n `83` status `ready` deltaP `15.9748` edge `0.1991` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.7642` n `83` status `ready` deltaP `22.5088` edge `0.1762` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
