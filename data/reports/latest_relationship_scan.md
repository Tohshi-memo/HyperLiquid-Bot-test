# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T22:07:43.600253+00:00`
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

- `news_risk_high->unknown_4h` score `772.7894` n `46` status `ready` deltaP `8.5698` edge `64.3492` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `224.4026` n `39` status `ready` deltaP `-2.1367` edge `18.7242` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.6494` n `46` status `ready` deltaP `8.8128` edge `4.0958` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `5.8213` n `54` status `ready` deltaP `8.8933` edge `0.445` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1713` n `39` status `ready` deltaP `27.2703` edge `-0.0054` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7316` n `46` status `ready` deltaP `12.5944` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.7076` n `42` status `ready` deltaP `5.3136` edge `0.0475` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `0.7029` n `54` status `ready` deltaP `10.0632` edge `0.0166` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `0.3077` n `46` status `ready` deltaP `8.2781` edge `0.0088` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2482` n `46` status `ready` deltaP `11.2142` edge `-0.0098` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1964` n `42` status `ready` deltaP `10.932` edge `-0.0008` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.2101` n `54` status `ready` deltaP `3.7037` edge `-0.0052` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.2412` n `54` status `ready` deltaP `10.5123` edge `-0.0275` maxDD `-3.5473`
- `news_risk_high->fx_1h` score `-0.6398` n `46` status `ready` deltaP `-6.5217` edge `0.0001` maxDD `-0.0917`
- `market_context_high->metal_1h` score `-0.756` n `54` status `ready` deltaP `-2.301` edge `-0.007` maxDD `-0.5858`
- `market_context_high->index_4h` score `-0.9827` n `42` status `ready` deltaP `-8.7253` edge `0.0105` maxDD `-0.2659`
- `market_context_high->equity_4h` score `-0.9854` n `42` status `ready` deltaP `-11.0119` edge `0.0519` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.2664` n `54` status `ready` deltaP `-7.2965` edge `-0.0071` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.3477` n `54` status `ready` deltaP `-0.133` edge `-0.0535` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
