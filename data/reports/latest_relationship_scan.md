# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T01:07:28.142820+00:00`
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

- `news_risk_high->unknown_24h` score `755.6917` n `42` status `ready` deltaP `3.6458` edge `62.95` maxDD `0.0`
- `risk_on_high->unknown_24h` score `664.4197` n `54` status `ready` deltaP `3.6458` edge `55.344` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `664.4197` n `54` status `ready` deltaP `3.6458` edge `55.344` maxDD `0.0`
- `market_context_high->unknown_24h` score `531.7705` n `235` status `ready` deltaP `3.6458` edge `44.2899` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.8356` n `54` status `ready` deltaP `5.6402` edge `19.1987` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.8356` n `54` status `ready` deltaP `5.6402` edge `19.1987` maxDD `0.0`
- `market_context_high->unknown_4h` score `144.0147` n `245` status `ready` deltaP `1.5586` edge `12.0081` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `86.6844` n `49` status `ready` deltaP `5.6402` edge `7.1861` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.8221` n `49` status `ready` deltaP `-5.5481` edge `4.7937` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.7156` n `54` status `ready` deltaP `-7.7401` edge `4.0549` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7156` n `54` status `ready` deltaP `-7.7401` edge `4.0549` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5909` n `245` status `ready` deltaP `0.1662` edge `2.9918` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `9.3857` n `42` status `ready` deltaP `48.3631` edge `0.4696` maxDD `-0.1239`
- `news_risk_high->crypto_major_24h` score `8.5841` n `42` status `ready` deltaP `30.1836` edge `1.1056` maxDD `-13.1703`
- `news_risk_high->metal_24h` score `6.5547` n `42` status `ready` deltaP `52.0833` edge `0.199` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `news_risk_high->crypto_alt_24h` score `2.2642` n `42` status `ready` deltaP `3.8443` edge `0.5623` maxDD `-17.812`
- `news_risk_high->index_24h` score `1.7712` n `42` status `ready` deltaP `26.2897` edge `0.0296` maxDD `-1.2479`
- `risk_on_high->fx_4h` score `1.4565` n `54` status `ready` deltaP `21.5221` edge `0.014` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
