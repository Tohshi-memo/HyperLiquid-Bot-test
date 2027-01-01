# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T04:22:30.055299+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11517`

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

- `risk_on_high->unknown_24h` score `479.2737` n `54` status `ready` deltaP `0.5208` edge `39.936` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `479.2737` n `54` status `ready` deltaP `0.5208` edge `39.936` maxDD `0.0`
- `news_risk_high->unknown_24h` score `441.1893` n `77` status `ready` deltaP `0.5208` edge `36.7623` maxDD `0.0`
- `market_context_high->unknown_24h` score `346.6245` n `235` status `ready` deltaP `0.5208` edge `28.8819` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5264` n `54` status `ready` deltaP `5.6402` edge `14.3396` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5264` n `54` status `ready` deltaP `5.6402` edge `14.3396` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1444` n `235` status `ready` deltaP `1.3849` edge `8.6034` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `76.5352` n `77` status `ready` deltaP `-7.8039` edge `6.4525` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `31.4287` n `77` status `ready` deltaP `3.0428` edge `2.6152` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.5382` n `54` status `ready` deltaP `-6.8419` edge `2.4508` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.5382` n `54` status `ready` deltaP `-6.8419` edge `2.4508` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.7274` n `235` status `ready` deltaP `1.0383` edge `1.8307` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.0602` n `54` status `ready` deltaP `60.7638` edge `0.1132` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.0602` n `54` status `ready` deltaP `60.7638` edge `0.1132` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.3734` n `77` status `ready` deltaP `37.0964` edge `0.0749` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8358` n `77` status `ready` deltaP `17.933` edge `0.0112` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.8079` n `77` status `ready` deltaP `17.3919` edge `-0.0044` maxDD `-0.5375`
- `news_risk_high->equity_24h` score `0.8002` n `77` status `ready` deltaP `16.4976` edge `0.1723` maxDD `-6.3757`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
