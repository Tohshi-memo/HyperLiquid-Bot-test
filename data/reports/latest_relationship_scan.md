# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T12:22:29.425718+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10361`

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

- `market_context_high->unknown_24h` score `839.5559` n `31` status `ready` deltaP `3.2986` edge `69.941` maxDD `0.0`
- `news_risk_high->unknown_24h` score `162.2663` n `49` status `ready` deltaP `3.2986` edge `13.5002` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.021` n `49` status `ready` deltaP `43.704` edge `6.4887` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.7986` n `49` status `ready` deltaP `39.0625` edge `5.4728` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.097` n `31` status `ready` deltaP `35.8367` edge `2.2762` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.57` n `31` status `ready` deltaP `46.1806` edge `2.1563` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.5903` n `31` status `ready` deltaP `52.439` edge `1.4496` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.0369` n `31` status `ready` deltaP `14.3425` edge `1.6541` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.3314` n `49` status `ready` deltaP `40.0582` edge `1.1111` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.425` n `49` status `ready` deltaP `32.0308` edge `0.9587` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.2005` n `49` status `ready` deltaP `28.5247` edge `0.7395` maxDD `-3.0365`
- `news_risk_high->unknown_1h` score `9.9753` n `49` status `ready` deltaP `1.5672` edge `0.8362` maxDD `-0.5632`
- `market_context_high->crypto_alt_4h` score `9.6332` n `31` status `ready` deltaP `29.5781` edge `0.6563` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1231` n `49` status `ready` deltaP `41.1777` edge `0.368` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3558` n `49` status `ready` deltaP `45.8298` edge `0.155` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1533` n `49` status `ready` deltaP `48.1328` edge `0.1128` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.4471` n `31` status `ready` deltaP `15.564` edge `0.2955` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2002` n `49` status `ready` deltaP `44.8606` edge `0.0699` maxDD `-0.183`
- `market_context_high->index_24h` score `3.3717` n `31` status `ready` deltaP `28.1866` edge `0.1318` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3359` n `49` status `ready` deltaP `29.7692` edge `0.0143` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
