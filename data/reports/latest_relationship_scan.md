# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T05:07:43.168903+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8363`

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

- `news_risk_high->unknown_4h` score `790.2862` n `46` status `ready` deltaP `10.0942` edge `65.7971` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `228.181` n `39` status `ready` deltaP `-2.8312` edge `19.0437` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.4731` n `46` status `ready` deltaP `8.214` edge `4.0851` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.4029` n `39` status `ready` deltaP `30.5689` edge `0.0023` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2661` n `46` status `ready` deltaP `20.2545` edge `0.0051` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.8429` n `46` status `ready` deltaP `13.9417` edge `0.003` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.5062` n `46` status `ready` deltaP `10.5647` edge `0.0101` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_4h` score `0.163` n `70` status `ready` deltaP `6.0758` edge `0.0262` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `-0.0167` n `82` status `ready` deltaP `5.1994` edge `0.0099` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.5604` n `46` status `ready` deltaP `-5.0247` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_4h` score `-0.8902` n `70` status `ready` deltaP `0.6272` edge `-0.0023` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.9908` n `82` status `ready` deltaP `-4.6006` edge `-0.0049` maxDD `-0.4261`
- `market_context_high->index_4h` score `-1.2595` n `70` status `ready` deltaP `-11.372` edge `-0.0008` maxDD `-0.4558`
- `news_risk_high->index_1h` score `-1.4943` n `46` status `ready` deltaP `-10.4921` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->crypto_alt_1h` score `-1.5498` n `82` status `ready` deltaP `3.6585` edge `-0.0512` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.6807` n `82` status `ready` deltaP `-8.8579` edge `-0.0057` maxDD `-0.6911`
- `market_context_high->index_1h` score `-1.7057` n `82` status `ready` deltaP `-12.772` edge `-0.0065` maxDD `-0.3732`
- `news_risk_high->commodity_1h` score `-1.9909` n `46` status `ready` deltaP `-16.1156` edge `-0.0057` maxDD `-0.222`
- `market_context_high->equity_4h` score `-2.2438` n `70` status `ready` deltaP `-13.6585` edge `-0.0586` maxDD `-4.7077`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
