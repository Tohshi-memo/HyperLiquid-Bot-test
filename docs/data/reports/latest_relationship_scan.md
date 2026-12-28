# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T01:37:27.461742+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12243`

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

- `news_risk_high->unknown_24h` score `789.0756` n `74` status `ready` deltaP `2.4306` edge `65.7401` maxDD `0.0`
- `risk_on_high->unknown_4h` score `324.7958` n `42` status `ready` deltaP `11.4329` edge `26.9901` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `324.7958` n `42` status `ready` deltaP `11.4329` edge `26.9901` maxDD `0.0`
- `market_context_high->unknown_24h` score `264.5154` n `88` status `ready` deltaP `1.2942` edge `22.0387` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `126.9681` n `168` status `ready` deltaP `6.0758` edge `10.5491` maxDD `-0.3812`
- `market_context_high->equity_24h` score `4.5723` n `88` status `ready` deltaP `25.1262` edge `0.4678` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.4249` n `74` status `ready` deltaP `-3.5078` edge `0.3364` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.2186` n `88` status `ready` deltaP `30.7292` edge `0.0372` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.055` n `74` status `ready` deltaP `19.1002` edge `0.0038` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.9848` n `88` status `ready` deltaP `12.6105` edge `0.072` maxDD `-2.587`
- `market_context_high->crypto_major_24h` score `0.9227` n `88` status `ready` deltaP `8.7437` edge `0.1515` maxDD `-6.6322`
- `news_risk_high->metal_24h` score `0.7972` n `74` status `ready` deltaP `22.0392` edge `-0.0394` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6449` n `74` status `ready` deltaP `11.709` edge `0.0015` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6151` n `74` status `ready` deltaP `16.0638` edge `0.0021` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.3571` n `42` status `ready` deltaP `14.1333` edge `0.005` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3571` n `42` status `ready` deltaP `14.1333` edge `0.005` maxDD `-0.2748`
- `market_context_high->equity_4h` score `0.3317` n `168` status `ready` deltaP `11.1353` edge `0.0891` maxDD `-5.9976`
- `market_context_high->index_4h` score `0.1674` n `168` status `ready` deltaP `9.9085` edge `0.0104` maxDD `-0.7333`
- `news_risk_high->metal_1h` score `0.136` n `74` status `ready` deltaP `6.1701` edge `-0.0001` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0046` n `54` status `ready` deltaP `6.4538` edge `0.0036` maxDD `-0.1104`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
