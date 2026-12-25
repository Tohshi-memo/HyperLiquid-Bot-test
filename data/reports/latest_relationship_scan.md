# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T14:37:34.924447+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `11738`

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

- `news_risk_high->unknown_1h` score `29.046` n `38` status `ready` deltaP `-2.34` edge `2.4637` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.3258` n `37` status `ready` deltaP `28.7121` edge `0.208` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `2.9624` n `37` status `ready` deltaP `19.9242` edge `0.1727` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.9117` n `37` status `ready` deltaP `23.0966` edge `0.0416` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7169` n `37` status `ready` deltaP `25.5933` edge `0.0021` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7219` n `38` status `ready` deltaP `12.3464` edge `-0.0008` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.6484` n `38` status `ready` deltaP `11.6609` edge `0.0558` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.5132` n `38` status `ready` deltaP `11.4482` edge `0.0523` maxDD `-2.3599`
- `news_risk_high->fx_4h` score `0.3489` n `37` status `ready` deltaP `15.4747` edge `-0.0005` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3251` n `140` status `ready` deltaP `11.8619` edge `0.0558` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.28` n `38` status `ready` deltaP `9.0923` edge `0.0011` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.3918` n `140` status `ready` deltaP `3.6998` edge `0.0038` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4351` n `140` status `ready` deltaP `2.5449` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5383` n `140` status `ready` deltaP `1.1976` edge `-0.0017` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5544` n `140` status `ready` deltaP `8.946` edge `0.0002` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.8656` n `140` status `ready` deltaP `3.2904` edge `0.0192` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-1.0173` n `140` status `ready` deltaP `-2.0531` edge `-0.0102` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0227` n `140` status `ready` deltaP `-4.277` edge `0.0051` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1139` n `140` status `ready` deltaP `-1.9164` edge `0.0033` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.5829` n `38` status `ready` deltaP `-10.6997` edge `-0.0064` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
