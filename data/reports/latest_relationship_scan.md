# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T00:22:45.207112+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11637`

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

- `news_risk_high->unknown_24h` score `435.3285` n `83` status `ready` deltaP `0.5208` edge `36.2739` maxDD `0.0`
- `risk_on_high->unknown_24h` score `434.2257` n `54` status `ready` deltaP `0.5208` edge `36.182` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `434.2257` n `54` status `ready` deltaP `0.5208` edge `36.182` maxDD `0.0`
- `market_context_high->unknown_24h` score `301.5765` n `235` status `ready` deltaP `0.5208` edge `25.1279` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.602` n `54` status `ready` deltaP `6.5549` edge `14.3398` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.602` n `54` status `ready` deltaP `6.5549` edge `14.3398` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.22` n `235` status `ready` deltaP `2.2996` edge `8.6036` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.3466` n `83` status `ready` deltaP `-7.0017` edge `5.4365` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6137` n `54` status `ready` deltaP `-6.2431` edge `2.4531` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6137` n `54` status `ready` deltaP `-6.2431` edge `2.4531` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.803` n `235` status `ready` deltaP `1.6371` edge `1.833` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9787` n `54` status `ready` deltaP `59.8958` edge `0.1122` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9787` n `54` status `ready` deltaP `59.8958` edge `0.1122` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.7981` n `83` status `ready` deltaP `4.1453` edge `0.3053` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.5205` n `83` status `ready` deltaP `37.4205` edge `0.085` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.4199` n `54` status `ready` deltaP `21.0648` edge `0.014` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4199` n `54` status `ready` deltaP `21.0648` edge `0.014` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8281` n `83` status `ready` deltaP `17.839` edge `-0.0057` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.7919` n `83` status `ready` deltaP `15.8224` edge `0.1983` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.7533` n `83` status `ready` deltaP `22.5088` edge `0.1748` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
