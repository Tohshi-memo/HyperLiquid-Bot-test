# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T04:37:38.869683+00:00`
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

- `news_risk_high->unknown_4h` score `787.2586` n `46` status `ready` deltaP `10.0942` edge `65.5448` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `220.3414` n `39` status `ready` deltaP `-2.8312` edge `18.3904` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3711` n `46` status `ready` deltaP `8.214` edge `4.0766` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3974` n `39` status `ready` deltaP `30.5689` edge `0.0016` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.831` n `46` status `ready` deltaP `13.792` edge `0.003` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4794` n `46` status `ready` deltaP `10.2598` edge `0.0099` maxDD `-0.0677`
- `market_context_high->commodity_4h` score `0.4166` n `68` status `ready` deltaP `7.7564` edge `0.0278` maxDD `-0.2499`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.1009` n `80` status `ready` deltaP `4.1018` edge `0.0102` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.576` n `46` status `ready` deltaP `-5.3241` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_4h` score `-0.6516` n `68` status `ready` deltaP `2.2239` edge `-0.0014` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.9161` n `80` status `ready` deltaP `-3.8024` edge `-0.0045` maxDD `-0.3863`
- `market_context_high->index_4h` score `-1.1736` n `68` status `ready` deltaP `-10.5003` edge `-0.0001` maxDD `-0.4289`
- `market_context_high->crypto_alt_1h` score `-1.4773` n `80` status `ready` deltaP `4.7006` edge `-0.0521` maxDD `-4.8541`
- `news_risk_high->index_1h` score `-1.4955` n `46` status `ready` deltaP `-10.4921` edge `-0.0065` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.6645` n `80` status `ready` deltaP `-9.2515` edge `-0.0059` maxDD `-0.6905`
- `market_context_high->index_1h` score `-1.8325` n `80` status `ready` deltaP `-14.2964` edge `-0.0069` maxDD `-0.3732`
- `news_risk_high->commodity_1h` score `-1.9897` n `46` status `ready` deltaP `-16.1156` edge `-0.0056` maxDD `-0.222`
- `market_context_high->equity_4h` score `-2.0668` n `68` status `ready` deltaP `-12.7869` edge `-0.0513` maxDD `-4.2747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
