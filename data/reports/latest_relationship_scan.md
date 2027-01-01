# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T23:07:26.109509+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11120`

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

- `news_risk_high->unknown_24h` score `699.2677` n `50` status `ready` deltaP `3.6458` edge `58.248` maxDD `0.0`
- `risk_on_high->unknown_24h` score `646.9921` n `54` status `ready` deltaP `3.6458` edge `53.8917` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `646.9921` n `54` status `ready` deltaP `3.6458` edge `53.8917` maxDD `0.0`
- `market_context_high->unknown_24h` score `514.3429` n `235` status `ready` deltaP `3.6458` edge `42.8376` maxDD `0.0`
- `risk_on_high->unknown_4h` score `221.1528` n `54` status `ready` deltaP `5.6402` edge `18.3918` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `221.1528` n `54` status `ready` deltaP `5.6402` edge `18.3918` maxDD `0.0`
- `news_risk_high->unknown_4h` score `135.054` n `57` status `ready` deltaP `5.6402` edge `11.2169` maxDD `0.0`
- `market_context_high->unknown_4h` score `134.3319` n `245` status `ready` deltaP `1.5586` edge `11.2012` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `62.8854` n `57` status `ready` deltaP `-3.2567` edge `5.2837` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `45.4812` n `54` status `ready` deltaP `-7.7401` edge `3.8687` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `45.4812` n `54` status `ready` deltaP `-7.7401` edge `3.8687` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `33.3565` n `245` status `ready` deltaP `0.1662` edge `2.8056` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.6143` n `50` status `ready` deltaP `47.7361` edge `0.4095` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4717` n `54` status `ready` deltaP `65.2777` edge `0.1174` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4717` n `54` status `ready` deltaP `65.2777` edge `0.1174` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.2341` n `50` status `ready` deltaP `36.0833` edge `0.1488` maxDD `-0.2546`
- `news_risk_high->crypto_major_24h` score `3.5846` n `50` status `ready` deltaP `17.9931` edge `0.7209` maxDD `-24.5033`
- `risk_on_high->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.9883` n `57` status `ready` deltaP `14.1638` edge `0.005` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
