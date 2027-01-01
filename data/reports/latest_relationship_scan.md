# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T12:07:31.024126+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10850`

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

- `news_risk_high->unknown_24h` score `625.9895` n `53` status `ready` deltaP `2.0833` edge `52.1519` maxDD `0.0`
- `risk_on_high->unknown_24h` score `538.7747` n `54` status `ready` deltaP `2.0833` edge `44.884` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `538.7747` n `54` status `ready` deltaP `2.0833` edge `44.884` maxDD `0.0`
- `market_context_high->unknown_24h` score `406.1255` n `235` status `ready` deltaP `2.0833` edge `33.8299` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.1472` n `54` status `ready` deltaP `5.6402` edge `14.058` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.1472` n `54` status `ready` deltaP `5.6402` edge `14.058` maxDD `0.0`
- `news_risk_high->unknown_4h` score `138.7608` n `53` status `ready` deltaP `5.6402` edge `11.5258` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.7652` n `235` status `ready` deltaP `1.3849` edge `8.3218` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `65.0019` n `53` status `ready` deltaP `-7.6404` edge `5.4893` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `35.9747` n `54` status `ready` deltaP `-7.291` edge `3.0735` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `35.9747` n `54` status `ready` deltaP `-7.291` edge `3.0735` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `25.3695` n `242` status `ready` deltaP `0.4837` edge `2.1379` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2972` n `53` status `ready` deltaP `45.9021` edge `0.3953` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.2635` n `54` status `ready` deltaP `63.0208` edge `0.1151` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.2635` n `54` status `ready` deltaP `63.0208` edge `0.1151` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7186` n `53` status `ready` deltaP `33.1925` edge `0.1297` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.8594` n `53` status `ready` deltaP `17.4955` edge `0.6802` maxDD `-27.4201`
- `risk_on_high->fx_4h` score `1.3213` n `54` status `ready` deltaP `19.9977` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3213` n `54` status `ready` deltaP `19.9977` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.763` n `53` status `ready` deltaP `15.888` edge `0.0155` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
