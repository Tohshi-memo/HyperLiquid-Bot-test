# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T05:37:41.088487+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8421`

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

- `news_risk_high->unknown_4h` score `793.3378` n `46` status `ready` deltaP `10.0942` edge `66.0514` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `236.0446` n `39` status `ready` deltaP `-2.8312` edge `19.699` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.4491` n `46` status `ready` deltaP `8.0643` edge `4.0841` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.4091` n `39` status `ready` deltaP `30.5689` edge `0.0031` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2673` n `46` status `ready` deltaP `20.2545` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.819` n `46` status `ready` deltaP `13.6423` edge `0.003` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.5074` n `46` status `ready` deltaP `10.5647` edge `0.0102` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.0319` n `84` status `ready` deltaP `5.0542` edge `0.0096` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.0823` n `72` status `ready` deltaP `4.4885` edge `0.0247` maxDD `-0.2517`
- `news_risk_high->fx_1h` score `-0.5604` n `46` status `ready` deltaP `-5.0247` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-1.0754` n `84` status `ready` deltaP `-5.6459` edge `-0.0049` maxDD `-0.4328`
- `market_context_high->fx_4h` score `-1.1192` n `72` status `ready` deltaP `-0.8807` edge `-0.003` maxDD `-0.4183`
- `market_context_high->index_4h` score `-1.3715` n `72` status `ready` deltaP `-12.1782` edge `-0.0012` maxDD `-0.476`
- `news_risk_high->index_1h` score `-1.5063` n `46` status `ready` deltaP `-10.6418` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.5884` n `84` status `ready` deltaP `-7.7345` edge `-0.0055` maxDD `-0.6911`
- `market_context_high->index_1h` score `-1.5992` n `84` status `ready` deltaP `-11.4699` edge `-0.0063` maxDD `-0.3732`
- `market_context_high->crypto_alt_1h` score `-1.6809` n `84` status `ready` deltaP `2.6804` edge `-0.0556` maxDD `-4.8541`
- `news_risk_high->commodity_1h` score `-1.9909` n `46` status `ready` deltaP `-16.1156` edge `-0.0057` maxDD `-0.222`
- `news_risk_high->crypto_major_4h` score `-2.3578` n `46` status `ready` deltaP `6.0644` edge `-0.1656` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
