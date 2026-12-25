# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T10:37:31.106832+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `news_risk_high->unknown_1h` score `38.7254` n `36` status `ready` deltaP `-0.5821` edge `3.2586` maxDD `-1.2083`
- `news_risk_high->metal_1h` score `0.7945` n `36` status `ready` deltaP `13.2236` edge `-0.0006` maxDD `-0.0414`
- `news_risk_high->fx_1h` score `0.7152` n `36` status `ready` deltaP `11.2608` edge `0.0017` maxDD `-0.0406`
- `news_risk_high->crypto_alt_1h` score `0.4554` n `36` status `ready` deltaP `9.3147` edge `0.0467` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.2435` n `36` status `ready` deltaP `9.5476` edge `0.0304` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.1952` n `140` status `ready` deltaP `11.1686` edge `0.0496` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3918` n `140` status `ready` deltaP `3.6998` edge `0.0038` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4273` n `140` status `ready` deltaP `2.6946` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6198` n `140` status `ready` deltaP `8.1838` edge `-0.0031` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6233` n `140` status `ready` deltaP `0.1497` edge `-0.0018` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-0.9932` n `140` status `ready` deltaP `-1.604` edge `-0.0101` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0446` n `140` status `ready` deltaP `-4.4295` edge `0.0033` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.0621` n `140` status `ready` deltaP `0.5174` edge `0.0125` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-1.0758` n `140` status `ready` deltaP `-1.1542` edge `0.0031` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6451` n `140` status `ready` deltaP `-0.1045` edge `-0.0021` maxDD `-1.0771`
- `news_risk_high->commodity_1h` score `-1.8525` n `36` status `ready` deltaP `-13.9055` edge `-0.0075` maxDD `-0.334`
- `news_risk_high->index_1h` score `-2.1832` n `36` status `ready` deltaP `-22.3054` edge `-0.0057` maxDD `-0.2026`
- `news_risk_high->equity_1h` score `-2.4519` n `36` status `ready` deltaP `-15.835` edge `-0.0414` maxDD `-1.2556`
- `market_context_high->equity_4h` score `-2.4912` n `140` status `ready` deltaP `-7.8484` edge `-0.0098` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.7987` n `140` status `ready` deltaP `-4.089` edge `-0.0246` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
