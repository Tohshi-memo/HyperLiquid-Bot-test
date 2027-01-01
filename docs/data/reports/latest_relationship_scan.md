# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T00:58:39.827038+00:00`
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

- `news_risk_high->unknown_24h` score `439.3221` n `83` status `ready` deltaP `0.5208` edge `36.6067` maxDD `0.0`
- `risk_on_high->unknown_24h` score `438.2193` n `54` status `ready` deltaP `0.5208` edge `36.5148` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `438.2193` n `54` status `ready` deltaP `0.5208` edge `36.5148` maxDD `0.0`
- `market_context_high->unknown_24h` score `305.5701` n `235` status `ready` deltaP `0.5208` edge `25.4607` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.7064` n `54` status `ready` deltaP `6.5549` edge `14.3485` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.7064` n `54` status `ready` deltaP `6.5549` edge `14.3485` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.3244` n `235` status `ready` deltaP `2.2996` edge `8.6123` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.3862` n `83` status `ready` deltaP `-7.0017` edge `5.4398` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6533` n `54` status `ready` deltaP `-6.2431` edge `2.4564` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6533` n `54` status `ready` deltaP `-6.2431` edge `2.4564` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.8426` n `235` status `ready` deltaP `1.6371` edge `1.8363` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9811` n `54` status `ready` deltaP `59.8958` edge `0.1124` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9811` n `54` status `ready` deltaP `59.8958` edge `0.1124` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.9025` n `83` status `ready` deltaP `4.1453` edge `0.314` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.4701` n `83` status `ready` deltaP `37.4205` edge `0.0808` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3943` n `54` status `ready` deltaP `20.7599` edge `0.0139` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3943` n `54` status `ready` deltaP `20.7599` edge `0.0139` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8281` n `83` status `ready` deltaP `17.839` edge `-0.0057` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.7471` n `83` status `ready` deltaP `15.5175` edge `0.1966` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.7322` n `83` status `ready` deltaP `22.5088` edge `0.1721` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
