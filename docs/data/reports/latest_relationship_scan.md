# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T01:52:25.628800+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11071`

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

- `news_risk_high->unknown_24h` score `784.7545` n `39` status `ready` deltaP `3.6458` edge `65.3719` maxDD `0.0`
- `risk_on_high->unknown_24h` score `670.6885` n `54` status `ready` deltaP `3.6458` edge `55.8664` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `670.6885` n `54` status `ready` deltaP `3.6458` edge `55.8664` maxDD `0.0`
- `market_context_high->unknown_24h` score `538.0393` n `235` status `ready` deltaP `3.6458` edge `44.8123` maxDD `0.0`
- `risk_on_high->unknown_4h` score `231.2604` n `54` status `ready` deltaP `5.6402` edge `19.2341` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `231.2604` n `54` status `ready` deltaP `5.6402` edge `19.2341` maxDD `0.0`
- `market_context_high->unknown_4h` score `144.4395` n `245` status `ready` deltaP `1.5586` edge `12.0435` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `105.9792` n `46` status `ready` deltaP `5.6402` edge `8.794` maxDD `0.0`
- `news_risk_high->unknown_1h` score `64.9521` n `46` status `ready` deltaP `-6.6129` edge `5.4783` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.7984` n `54` status `ready` deltaP `-7.7401` edge `4.0618` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7984` n `54` status `ready` deltaP `-7.7401` edge `4.0618` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.6737` n `245` status `ready` deltaP `0.1662` edge `2.9987` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `10.5604` n `39` status `ready` deltaP `36.0444` edge `1.2659` maxDD `-9.8503`
- `news_risk_high->equity_24h` score `9.5576` n `39` status `ready` deltaP `48.5176` edge `0.4829` maxDD `-0.1239`
- `news_risk_high->metal_24h` score `6.8399` n `39` status `ready` deltaP `52.6042` edge `0.2193` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `news_risk_high->crypto_alt_24h` score `4.1576` n `39` status `ready` deltaP `8.2399` edge `0.7127` maxDD `-13.7684`
- `news_risk_high->metal_4h` score `1.6507` n `46` status `ready` deltaP `25.2121` edge `0.0012` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `1.4955` n `54` status `ready` deltaP `21.9794` edge `0.0142` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
