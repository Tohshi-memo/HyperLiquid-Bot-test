# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T13:07:31.372884+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11002`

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

- `news_risk_high->unknown_24h` score `633.2119` n `53` status `ready` deltaP `2.6042` edge `52.7503` maxDD `0.0`
- `risk_on_high->unknown_24h` score `545.9971` n `54` status `ready` deltaP `2.6042` edge `45.4824` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `545.9971` n `54` status `ready` deltaP `2.6042` edge `45.4824` maxDD `0.0`
- `market_context_high->unknown_24h` score `413.3479` n `235` status `ready` deltaP `2.6042` edge `34.4283` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.602` n `54` status `ready` deltaP `5.6402` edge `14.0959` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.602` n `54` status `ready` deltaP `5.6402` edge `14.0959` maxDD `0.0`
- `news_risk_high->unknown_4h` score `139.2156` n `53` status `ready` deltaP `5.6402` edge `11.5637` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.22` n `235` status `ready` deltaP `1.3849` edge `8.3597` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `61.9447` n `54` status `ready` deltaP `-7.291` edge `5.2322` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.0695` n `54` status `ready` deltaP `-7.291` edge `3.0814` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.0695` n `54` status `ready` deltaP `-7.291` edge `3.0814` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `23.9448` n `245` status `ready` deltaP `0.6153` edge `2.0183` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.3068` n `53` status `ready` deltaP `45.9021` edge `0.3961` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.3239` n `54` status `ready` deltaP `63.7152` edge `0.1155` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.3239` n `54` status `ready` deltaP `63.7152` edge `0.1155` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7042` n `53` status `ready` deltaP `33.1925` edge `0.1285` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.8399` n `53` status `ready` deltaP `17.4955` edge `0.6777` maxDD `-27.4201`
- `risk_on_high->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.7282` n `54` status `ready` deltaP `15.2639` edge `0.0152` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
