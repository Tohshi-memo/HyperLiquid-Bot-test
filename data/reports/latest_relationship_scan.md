# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T08:37:41.058012+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5579`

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

- `news_risk_high->unknown_4h` score `964.2354` n `39` status `ready` deltaP `5.8748` edge `80.321` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `528.1693` n `31` status `ready` deltaP `3.6458` edge `43.9898` maxDD `0.0`
- `news_risk_high->unknown_24h` score `479.2102` n `39` status `ready` deltaP `-4.0465` edge `39.9709` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `255.8895` n `36` status `ready` deltaP `4.5908` edge `21.3127` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `41.3525` n `39` status `ready` deltaP `8.437` edge `3.4069` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5055` n `31` status `ready` deltaP `19.5788` edge `0.7276` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.1948` n `31` status `ready` deltaP `17.4955` edge `0.5612` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.1539` n `31` status `ready` deltaP `35.4615` edge `0.2029` maxDD `-0.1186`
- `market_context_high->metal_24h` score `2.9879` n `31` status `ready` deltaP `23.8744` edge `0.1316` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.8176` n `36` status `ready` deltaP `28.9754` edge `0.0627` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7318` n `31` status `ready` deltaP `18.246` edge `0.1912` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3932` n `31` status `ready` deltaP `27.5202` edge `0.0405` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.4634` n `36` status `ready` deltaP `16.8164` edge `0.0316` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4623` n `36` status `ready` deltaP `11.416` edge `0.0779` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2084` n `39` status `ready` deltaP `18.4412` edge `0.0119` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1327` n `39` status `ready` deltaP `18.3162` edge `0.0069` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0003` n `39` status `ready` deltaP `22.062` edge `0.0074` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.3519` n `36` status `ready` deltaP `-8.7568` edge `0.1771` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.2787` n `39` status `ready` deltaP `8.9744` edge `0.0016` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.0961` n `39` status `ready` deltaP `6.7152` edge `0.0007` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
