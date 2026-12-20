# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T04:07:27.889555+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8381`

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

- `news_risk_high->unknown_4h` score `781.1194` n `46` status `ready` deltaP `10.0942` edge `65.0332` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `220.543` n `39` status `ready` deltaP `-2.8312` edge `18.4072` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3303` n `46` status `ready` deltaP `8.0643` edge `4.0742` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3822` n `39` status `ready` deltaP `30.3953` edge `0.0008` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.8058` n `46` status `ready` deltaP `13.4926` edge `0.0029` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.654` n `66` status `ready` deltaP `9.2341` edge `0.0294` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.4538` n `46` status `ready` deltaP `9.955` edge `0.0098` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2727` n `46` status `ready` deltaP `11.6715` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.1932` n `78` status `ready` deltaP `2.948` edge `0.0102` maxDD `-0.3427`
- `market_context_high->fx_4h` score `-0.2643` n `66` status `ready` deltaP `3.9173` edge `-0.0006` maxDD `-0.4183`
- `news_risk_high->fx_1h` score `-0.5923` n `46` status `ready` deltaP `-5.6235` edge `0.0002` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.841` n `78` status `ready` deltaP `-2.948` edge `-0.004` maxDD `-0.3812`
- `market_context_high->index_4h` score `-1.1152` n `66` status `ready` deltaP `-9.5575` edge `0.0006` maxDD `-0.3883`
- `news_risk_high->index_1h` score `-1.5087` n `46` status `ready` deltaP `-10.6418` edge `-0.0066` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.5094` n `78` status `ready` deltaP `-8.5253` edge `-0.0062` maxDD `-0.6864`
- `market_context_high->crypto_alt_1h` score `-1.6908` n `78` status `ready` deltaP `3.5468` edge `-0.0622` maxDD `-4.8541`
- `market_context_high->index_1h` score `-1.8725` n `78` status `ready` deltaP `-14.7666` edge `-0.0071` maxDD `-0.3732`
- `market_context_high->equity_4h` score `-1.9094` n `66` status `ready` deltaP `-11.8441` edge `-0.0431` maxDD `-3.8187`
- `news_risk_high->commodity_1h` score `-1.9909` n `46` status `ready` deltaP `-16.1156` edge `-0.0057` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
