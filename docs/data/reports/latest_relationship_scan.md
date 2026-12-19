# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T07:52:47.216618+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5285`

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

- `news_risk_high->unknown_4h` score `933.3972` n `39` status `ready` deltaP `7.2467` edge `77.742` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `490.6085` n `36` status `ready` deltaP `6.0659` edge `40.8436` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.1417` n `37` status `ready` deltaP `6.5383` edge `21.2374` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `192.845` n `39` status `ready` deltaP `-1.6264` edge `16.091` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.0383` n `39` status `ready` deltaP `9.934` edge `4.0374` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.7495` n `36` status `ready` deltaP `16.0697` edge `0.438` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.0493` n `36` status `ready` deltaP `15.8771` edge `0.2564` maxDD `-6.9842`
- `market_context_high->commodity_24h` score `2.7001` n `36` status `ready` deltaP `23.8783` edge `0.1035` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.5222` n `36` status `ready` deltaP `22.1307` edge `0.1045` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.3256` n `37` status `ready` deltaP `25.8254` edge `0.0427` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.9206` n `36` status `ready` deltaP `23.368` edge `0.0288` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3341` n `37` status `ready` deltaP `15.9209` edge `0.0268` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.0344` n `39` status `ready` deltaP `16.612` edge `0.0096` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.8779` n `39` status `ready` deltaP `23.0236` edge `-0.0147` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.865` n `37` status `ready` deltaP `6.7156` edge `0.0596` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `0.7076` n `39` status `ready` deltaP `13.4381` edge `0.004` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2343` n `39` status `ready` deltaP `8.0762` edge `0.0019` maxDD `-0.056`
- `market_context_high->equity_24h` score `0.0638` n `36` status `ready` deltaP `19.9066` edge `-0.0422` maxDD `-5.1486`
- `market_context_high->fx_24h` score `-0.1347` n `36` status `ready` deltaP `10.3264` edge `-0.0172` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.1864` n `39` status `ready` deltaP `3.6664` edge `-0.0152` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
