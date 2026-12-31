# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T22:07:24.838121+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12507`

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

- `news_risk_high->unknown_24h` score `400.5201` n `83` status `ready` deltaP `0.5208` edge `33.3732` maxDD `0.0`
- `risk_on_high->unknown_24h` score `399.4173` n `54` status `ready` deltaP `0.5208` edge `33.2813` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `399.4173` n `54` status `ready` deltaP `0.5208` edge `33.2813` maxDD `0.0`
- `market_context_high->unknown_24h` score `266.7681` n `235` status `ready` deltaP `0.5208` edge `22.2272` maxDD `0.0`
- `risk_on_high->unknown_4h` score `166.4662` n `54` status `ready` deltaP `6.4024` edge `13.8295` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `166.4662` n `54` status `ready` deltaP `6.4024` edge `13.8295` maxDD `0.0`
- `market_context_high->unknown_4h` score `97.0842` n `235` status `ready` deltaP `2.1471` edge `8.0933` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `57.6086` n `83` status `ready` deltaP `-6.5525` edge `4.872` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `21.8757` n `54` status `ready` deltaP `-5.7939` edge `1.8886` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `21.8757` n `54` status `ready` deltaP `-5.7939` edge `1.8886` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `15.0649` n `235` status `ready` deltaP `2.0863` edge `1.2685` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9607` n `54` status `ready` deltaP `59.8958` edge `0.1107` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9607` n `54` status `ready` deltaP `59.8958` edge `0.1107` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7473` n `83` status `ready` deltaP `37.4205` edge `0.1039` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.5211` n `54` status `ready` deltaP `22.2843` edge `0.0143` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5211` n `54` status `ready` deltaP `22.2843` edge `0.0143` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `0.8508` n `83` status `ready` deltaP `22.5088` edge `0.1873` maxDD `-3.596`
- `news_risk_high->crypto_alt_4h` score `0.8149` n `83` status `ready` deltaP `15.9748` edge `0.1992` maxDD `-13.0232`
- `news_risk_high->metal_4h` score `0.7563` n `83` status `ready` deltaP `17.0768` edge `-0.0066` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6016` n `83` status `ready` deltaP `13.7129` edge `0.0093` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
