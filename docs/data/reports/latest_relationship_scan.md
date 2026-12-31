# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T05:07:32.851845+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12711`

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

- `risk_on_high->unknown_24h` score `407.0962` n `54` status `ready` deltaP `0.8681` edge `33.9189` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `407.0962` n `54` status `ready` deltaP `0.8681` edge `33.9189` maxDD `0.0`
- `news_risk_high->unknown_24h` score `388.5514` n `80` status `ready` deltaP `0.8681` edge `32.3735` maxDD `0.0`
- `market_context_high->unknown_24h` score `312.3106` n `228` status `ready` deltaP `0.8681` edge `26.0201` maxDD `0.0`
- `risk_on_high->unknown_4h` score `125.833` n `54` status `ready` deltaP `6.4024` edge `10.4434` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `125.833` n `54` status `ready` deltaP `6.4024` edge `10.4434` maxDD `0.0`
- `market_context_high->unknown_4h` score `51.4849` n `238` status `ready` deltaP `2.2007` edge `4.293` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.7041` n `83` status `ready` deltaP `-6.1034` edge `2.9603` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.3615` n `54` status `ready` deltaP `54.3402` edge `0.0978` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.3615` n `54` status `ready` deltaP `54.3402` edge `0.0978` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.3191` n `80` status `ready` deltaP `41.5278` edge `0.2075` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.9792` n `80` status `ready` deltaP `28.1597` edge `0.2943` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.9444` n `80` status `ready` deltaP `14.5139` edge `0.3826` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.2606` n `54` status `ready` deltaP `19.388` edge `0.0119` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2606` n `54` status `ready` deltaP `19.388` edge `0.0119` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8611` n `83` status `ready` deltaP `16.4671` edge `0.0062` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5463` n `83` status `ready` deltaP `12.8147` edge `0.0082` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2766` n `83` status `ready` deltaP `9.3211` edge `0.0009` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2181` n `83` status `ready` deltaP `13.6093` edge `0.0002` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0152` n `54` status `ready` deltaP `6.3983` edge `0.0028` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
