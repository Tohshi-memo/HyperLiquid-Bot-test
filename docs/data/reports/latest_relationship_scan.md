# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T07:07:47.155183+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8267`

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

- `news_risk_high->unknown_4h` score `799.4883` n `46` status `ready` deltaP `10.5515` edge `66.5609` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `309.7906` n `39` status `ready` deltaP `-2.8312` edge `25.8445` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `55.2199` n `46` status `ready` deltaP `8.0643` edge `4.565` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.431` n `39` status `ready` deltaP `30.5689` edge `0.0059` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2697` n `46` status `ready` deltaP `20.2545` edge `0.0054` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7699` n `46` status `ready` deltaP `13.0435` edge `0.0029` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4952` n `46` status `ready` deltaP `10.4123` edge `0.0102` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.168` n `85` status `ready` deltaP `2.3424` edge `0.0088` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.4701` n `73` status `ready` deltaP `3.7274` edge `0.0238` maxDD `-0.3596`
- `news_risk_high->fx_1h` score `-0.5837` n `46` status `ready` deltaP `-5.4738` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.8106` n `85` status `ready` deltaP `-3.0697` edge `-0.0044` maxDD `-0.415`
- `market_context_high->crypto_alt_1h` score `-1.0552` n `85` status `ready` deltaP `2.0641` edge `-0.0467` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.193` n `85` status `ready` deltaP `-2.9412` edge `-0.0045` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.406` n `73` status `ready` deltaP `-11.4935` edge `-0.0017` maxDD `-0.4881`
- `market_context_high->fx_4h` score `-1.5025` n `73` status `ready` deltaP `-1.6037` edge `-0.0048` maxDD `-0.4438`
- `news_risk_high->index_1h` score `-1.5063` n `46` status `ready` deltaP `-10.6418` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.5467` n `85` status `ready` deltaP `-10.7696` edge `-0.0066` maxDD `-0.3732`
- `news_risk_high->commodity_1h` score `-1.9658` n `46` status `ready` deltaP `-15.8162` edge `-0.0056` maxDD `-0.222`
- `news_risk_high->crypto_major_4h` score `-2.4254` n `46` status `ready` deltaP `5.4546` edge `-0.1702` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
