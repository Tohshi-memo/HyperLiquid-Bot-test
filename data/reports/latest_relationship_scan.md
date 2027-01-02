# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T00:37:25.279302+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11093`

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

- `news_risk_high->unknown_24h` score `738.3853` n `44` status `ready` deltaP `3.6458` edge `61.5078` maxDD `0.0`
- `risk_on_high->unknown_24h` score `660.2269` n `54` status `ready` deltaP `3.6458` edge `54.9946` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `660.2269` n `54` status `ready` deltaP `3.6458` edge `54.9946` maxDD `0.0`
- `market_context_high->unknown_24h` score `527.5777` n `235` status `ready` deltaP `3.6458` edge `43.9405` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.6688` n `54` status `ready` deltaP `5.6402` edge `19.1848` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.6688` n `54` status `ready` deltaP `5.6402` edge `19.1848` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.8479` n `245` status `ready` deltaP `1.5586` edge `11.9942` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `73.9776` n `51` status `ready` deltaP `5.6402` edge `6.1272` maxDD `0.0`
- `news_risk_high->unknown_1h` score `51.0509` n `51` status `ready` deltaP `-4.9079` edge `4.3085` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.7012` n `54` status `ready` deltaP `-7.7401` edge `4.0537` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7012` n `54` status `ready` deltaP `-7.7401` edge `4.0537` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5765` n `245` status `ready` deltaP `0.1662` edge `2.9906` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `9.2` n `44` status `ready` deltaP `48.2323` edge `0.455` maxDD `-0.1239`
- `news_risk_high->crypto_major_24h` score `7.3188` n `44` status `ready` deltaP `26.7204` edge `1.0048` maxDD `-15.5702`
- `risk_on_high->fx_24h` score `6.517` n `54` status `ready` deltaP `65.7986` edge `0.1177` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.517` n `54` status `ready` deltaP `65.7986` edge `0.1177` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.9138` n `44` status `ready` deltaP `47.5378` edge `0.1849` maxDD `-0.0537`
- `news_risk_high->index_24h` score `1.4721` n `44` status `ready` deltaP `23.8005` edge `0.0296` maxDD `-1.2479`
- `risk_on_high->fx_4h` score `1.4297` n `54` status `ready` deltaP `21.2172` edge `0.0138` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4297` n `54` status `ready` deltaP `21.2172` edge `0.0138` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
