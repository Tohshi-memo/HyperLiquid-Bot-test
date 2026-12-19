# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T22:37:35.976823+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8637`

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

- `news_risk_high->unknown_4h` score `772.5098` n `46` status `ready` deltaP `8.5698` edge `64.3259` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `224.0318` n `39` status `ready` deltaP `-2.1367` edge `18.6933` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5882` n `46` status `ready` deltaP `8.6631` edge `4.0917` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `3.3348` n `56` status `ready` deltaP `9.2066` edge `0.2357` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1729` n `39` status `ready` deltaP `27.2703` edge `-0.0052` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.8211` n `44` status `ready` deltaP `6.9568` edge `0.046` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `0.7876` n `56` status `ready` deltaP `11.1527` edge `0.0164` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.7316` n `46` status `ready` deltaP `12.5944` edge `0.0027` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.2821` n `46` status `ready` deltaP `7.9733` edge `0.0087` maxDD `-0.0677`
- `market_context_high->fx_4h` score `0.2816` n `44` status `ready` deltaP `12.5554` edge `-0.0007` maxDD `-0.4183`
- `news_risk_high->commodity_4h` score `0.2308` n `46` status `ready` deltaP `10.9094` edge `-0.01` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.1196` n `56` status `ready` deltaP `11.6018` edge `-0.0138` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.2077` n `56` status `ready` deltaP `3.7211` edge `-0.005` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.8588` n `44` status `ready` deltaP `-6.2361` edge `0.0098` maxDD `-0.2659`
- `market_context_high->metal_1h` score `-0.8911` n `56` status `ready` deltaP `-4.0205` edge `-0.0068` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-0.928` n `44` status `ready` deltaP `-8.8276` edge `0.0447` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.3987` n `56` status `ready` deltaP `-8.9499` edge `-0.0071` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.534` n `56` status `ready` deltaP `-2.1172` edge `-0.0558` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
