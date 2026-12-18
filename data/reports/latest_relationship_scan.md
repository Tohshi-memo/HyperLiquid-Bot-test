# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T13:22:33.999174+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `967.6795` n `39` status `ready` deltaP `7.8565` edge `80.5948` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `667.5421` n `36` status `ready` deltaP `3.6458` edge `55.6042` maxDD `0.0`
- `news_risk_high->unknown_24h` score `369.7786` n `39` status `ready` deltaP `-4.0465` edge `30.8516` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.5293` n `36` status `ready` deltaP `5.9381` edge `22.0237` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.9923` n `39` status `ready` deltaP `9.7843` edge `4.1179` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2069` n `36` status `ready` deltaP `19.0972` edge `0.6226` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.8086` n `36` status `ready` deltaP `10.9375` edge `0.3526` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9986` n `36` status `ready` deltaP `29.8736` edge `0.0718` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8935` n `36` status `ready` deltaP `20.3125` edge `0.1909` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7498` n `36` status `ready` deltaP `30.2083` edge `0.0523` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.7419` n `36` status `ready` deltaP `22.9167` edge `0.1134` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.5866` n `36` status `ready` deltaP `14.4097` edge `0.078` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.4538` n `36` status `ready` deltaP `16.8164` edge `0.0308` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.3983` n `36` status `ready` deltaP `11.1111` edge `0.0746` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2354` n `39` status `ready` deltaP `18.8986` edge `0.0111` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.9052` n `39` status `ready` deltaP `22.062` edge `-0.0048` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.9003` n `39` status `ready` deltaP `15.8771` edge `0.0038` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2873` n `39` status `ready` deltaP `8.9744` edge `0.0027` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2247` n `36` status `ready` deltaP `-9.8239` edge `0.1679` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0545` n `39` status `ready` deltaP `6.4103` edge `-0.0026` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
