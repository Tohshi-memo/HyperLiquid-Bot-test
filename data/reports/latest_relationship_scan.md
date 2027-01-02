# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T01:22:26.516214+00:00`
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

- `news_risk_high->unknown_24h` score `765.0481` n `41` status `ready` deltaP `3.6458` edge `63.7297` maxDD `0.0`
- `risk_on_high->unknown_24h` score `666.5065` n `54` status `ready` deltaP `3.6458` edge `55.5179` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `666.5065` n `54` status `ready` deltaP `3.6458` edge `55.5179` maxDD `0.0`
- `market_context_high->unknown_24h` score `533.8573` n `235` status `ready` deltaP `3.6458` edge `44.4638` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.9748` n `54` status `ready` deltaP `5.6402` edge `19.2103` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.9748` n `54` status `ready` deltaP `5.6402` edge `19.2103` maxDD `0.0`
- `market_context_high->unknown_4h` score `144.1539` n `245` status `ready` deltaP `1.5586` edge `12.0197` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `92.7888` n `48` status `ready` deltaP `5.6402` edge `7.6948` maxDD `0.0`
- `news_risk_high->unknown_1h` score `59.9389` n `48` status `ready` deltaP `-5.8883` edge `5.0557` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.7204` n `54` status `ready` deltaP `-7.7401` edge `4.0553` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7204` n `54` status `ready` deltaP `-7.7401` edge `4.0553` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5957` n `245` status `ready` deltaP `0.1662` edge `2.9922` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `9.4647` n `41` status `ready` deltaP `48.4206` edge `0.4758` maxDD `-0.1239`
- `news_risk_high->crypto_major_24h` score `9.1331` n `41` status `ready` deltaP `32.0419` edge `1.1497` maxDD `-12.3918`
- `news_risk_high->metal_24h` score `6.6454` n `41` status `ready` deltaP `52.2569` edge `0.2054` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `news_risk_high->crypto_alt_24h` score `2.8011` n `41` status `ready` deltaP `5.238` edge `0.6044` maxDD `-16.7502`
- `news_risk_high->index_24h` score `1.9268` n `41` status `ready` deltaP `27.6254` edge `0.0295` maxDD `-1.2479`
- `risk_on_high->fx_4h` score `1.4687` n `54` status `ready` deltaP `21.6746` edge `0.014` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
