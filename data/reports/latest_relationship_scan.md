# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T05:22:33.453596+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8431`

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

- `news_risk_high->unknown_4h` score `793.3294` n `46` status `ready` deltaP `10.0942` edge `66.0507` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `232.1062` n `39` status `ready` deltaP `-2.8312` edge `19.3708` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.4443` n `46` status `ready` deltaP `8.0643` edge `4.0837` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.406` n `39` status `ready` deltaP `30.5689` edge `0.0027` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2673` n `46` status `ready` deltaP `20.2545` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.831` n `46` status `ready` deltaP `13.792` edge `0.003` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.5062` n `46` status `ready` deltaP `10.5647` edge `0.0101` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_4h` score `0.039` n `71` status `ready` deltaP `5.2709` edge `0.0254` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `0.0113` n `83` status `ready` deltaP `5.5786` edge `0.0097` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.5604` n `46` status `ready` deltaP `-5.0247` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_4h` score `-1.0049` n `71` status `ready` deltaP `-0.1374` edge `-0.0026` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-1.0335` n `83` status `ready` deltaP `-5.1295` edge `-0.0049` maxDD `-0.4292`
- `market_context_high->index_4h` score `-1.315` n `71` status `ready` deltaP `-11.7829` edge `-0.0009` maxDD `-0.4639`
- `news_risk_high->index_1h` score `-1.5063` n `46` status `ready` deltaP `-10.6418` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->crypto_alt_1h` score `-1.6148` n `83` status `ready` deltaP `3.1617` edge `-0.0533` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.6339` n `83` status `ready` deltaP `-8.2876` edge `-0.0056` maxDD `-0.6911`
- `market_context_high->index_1h` score `-1.6577` n `83` status `ready` deltaP `-12.1871` edge `-0.0064` maxDD `-0.3732`
- `news_risk_high->commodity_1h` score `-2.0029` n `46` status `ready` deltaP `-16.2653` edge `-0.0057` maxDD `-0.222`
- `market_context_high->equity_4h` score `-2.3472` n `71` status `ready` deltaP `-14.0695` edge `-0.0624` maxDD `-4.9114`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
