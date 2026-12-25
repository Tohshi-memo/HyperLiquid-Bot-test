# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T14:52:35.561309+00:00`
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

- `news_risk_high->unknown_1h` score `28.734` n `38` status `ready` deltaP `-2.34` edge `2.4377` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.4232` n `37` status `ready` deltaP `28.8645` edge `0.2151` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.0442` n `37` status `ready` deltaP `20.0767` edge `0.1785` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.9105` n `37` status `ready` deltaP `23.0966` edge `0.0415` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7193` n `37` status `ready` deltaP `25.5933` edge `0.0023` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7219` n `38` status `ready` deltaP `12.3464` edge `-0.0008` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.664` n `38` status `ready` deltaP `11.8106` edge `0.0568` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.5334` n `38` status `ready` deltaP `11.5979` edge `0.0539` maxDD `-2.3599`
- `news_risk_high->fx_4h` score `0.3481` n `37` status `ready` deltaP `15.4747` edge `-0.0006` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3299` n `140` status `ready` deltaP `11.8619` edge `0.0562` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.2714` n `38` status `ready` deltaP `8.9426` edge `0.001` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.3918` n `140` status `ready` deltaP `3.6998` edge `0.0038` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4265` n `140` status `ready` deltaP `2.6946` edge `-0.0003` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5515` n `140` status `ready` deltaP `1.0479` edge `-0.0018` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5552` n `140` status `ready` deltaP `8.946` edge `0.0001` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.8519` n `140` status `ready` deltaP `3.4637` edge `0.0198` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-1.008` n `140` status `ready` deltaP `-1.9034` edge `-0.01` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0116` n `140` status `ready` deltaP `-4.1246` edge `0.0055` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1123` n `140` status `ready` deltaP `-1.9164` edge `0.0035` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.5685` n `38` status `ready` deltaP `-10.55` edge `-0.0062` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
