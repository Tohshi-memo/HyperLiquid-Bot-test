# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T22:22:38.554296+00:00`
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

- `news_risk_high->unknown_4h` score `772.6502` n `46` status `ready` deltaP `8.5698` edge `64.3376` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `224.2214` n `39` status `ready` deltaP `-2.1367` edge `18.7091` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.6302` n `46` status `ready` deltaP `8.6631` edge `4.0952` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `4.2754` n `55` status `ready` deltaP `8.9793` edge `0.3156` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1721` n `39` status `ready` deltaP `27.2703` edge `-0.0053` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.7667` n `43` status `ready` deltaP `6.1578` edge `0.0468` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `0.7462` n `55` status `ready` deltaP `10.6206` edge `0.0165` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.7316` n `46` status `ready` deltaP `12.5944` edge `0.0027` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.2955` n `46` status `ready` deltaP `8.1257` edge `0.0088` maxDD `-0.0677`
- `market_context_high->fx_4h` score `0.2404` n `43` status `ready` deltaP `11.7626` edge `-0.0007` maxDD `-0.4183`
- `news_risk_high->commodity_4h` score `0.2395` n `46` status `ready` deltaP `11.0618` edge `-0.0099` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.2437` n `55` status `ready` deltaP `11.0697` edge `-0.0206` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.2523` n `55` status `ready` deltaP `2.877` edge `-0.0051` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->metal_1h` score `-0.8236` n `55` status `ready` deltaP `-3.1764` edge `-0.0068` maxDD `-0.5858`
- `market_context_high->index_4h` score `-0.9196` n `43` status `ready` deltaP `-7.4518` edge `0.0101` maxDD `-0.2659`
- `market_context_high->equity_4h` score `-0.9552` n `43` status `ready` deltaP `-9.8908` edge `0.0483` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.3325` n `55` status `ready` deltaP `-8.1383` edge `-0.007` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.4441` n `55` status `ready` deltaP `-1.1431` edge `-0.0548` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
