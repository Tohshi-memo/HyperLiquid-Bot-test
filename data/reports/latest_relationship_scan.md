# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T06:52:27.808111+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11382`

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

- `risk_on_high->unknown_24h` score `499.5117` n `54` status `ready` deltaP `0.5208` edge `41.6225` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `499.5117` n `54` status `ready` deltaP `0.5208` edge `41.6225` maxDD `0.0`
- `news_risk_high->unknown_24h` score `493.4241` n `67` status `ready` deltaP `0.5208` edge `41.1152` maxDD `0.0`
- `market_context_high->unknown_24h` score `366.8625` n `235` status `ready` deltaP `0.5208` edge `30.5684` maxDD `0.0`
- `risk_on_high->unknown_4h` score `173.274` n `54` status `ready` deltaP `5.6402` edge `14.4019` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `173.274` n `54` status `ready` deltaP `5.6402` edge `14.4019` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.892` n `235` status `ready` deltaP `1.3849` edge `8.6657` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `102.7067` n `67` status `ready` deltaP `-8.9195` edge `8.6409` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `56.1393` n `67` status `ready` deltaP `2.6551` edge `4.677` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.6594` n `54` status `ready` deltaP `-6.5425` edge `2.4589` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6594` n `54` status `ready` deltaP `-6.5425` edge `2.4589` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.8486` n `235` status `ready` deltaP `1.3377` edge `1.8388` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `3.996` n `67` status `ready` deltaP `26.1894` edge `0.2572` maxDD `-3.2367`
- `news_risk_high->metal_24h` score `3.5626` n `67` status `ready` deltaP `36.5672` edge `0.0942` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3383` n `54` status `ready` deltaP `20.1502` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3383` n `54` status `ready` deltaP `20.1502` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8455` n `67` status `ready` deltaP `17.9082` edge `0.0126` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.4239` n `67` status `ready` deltaP `3.1325` edge `0.113` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
