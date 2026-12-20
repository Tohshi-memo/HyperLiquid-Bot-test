# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T03:22:32.684669+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8399`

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

- `news_risk_high->unknown_4h` score `775.3366` n `46` status `ready` deltaP `10.0942` edge `64.5513` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.0218` n `39` status `ready` deltaP `-2.8312` edge `18.4471` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.4515` n `46` status `ready` deltaP `8.3637` edge `4.0823` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3457` n `39` status `ready` deltaP `29.8745` edge `-0.0004` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2637` n `46` status `ready` deltaP `20.2545` edge `0.0049` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.0477` n `63` status `ready` deltaP `11.8153` edge `0.0325` maxDD `-0.2499`
- `news_risk_high->metal_1h` score `0.7926` n `46` status `ready` deltaP `13.3429` edge `0.0028` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4149` n `46` status `ready` deltaP `9.4976` edge `0.0096` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2553` n `46` status `ready` deltaP `11.3667` edge `-0.0099` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.128` n `75` status `ready` deltaP `4.9521` edge `0.0111` maxDD `-0.3427`
- `market_context_high->fx_4h` score `-0.0211` n `63` status `ready` deltaP `6.659` edge `-0.0002` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.5192` n `75` status `ready` deltaP `-2.4351` edge `-0.0039` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.5931` n `46` status `ready` deltaP `-5.6235` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-1.0159` n `63` status `ready` deltaP `-7.9946` edge `0.002` maxDD `-0.3159`
- `market_context_high->metal_1h` score `-1.2313` n `75` status `ready` deltaP `-7.0339` edge `-0.006` maxDD `-0.6437`
- `news_risk_high->index_1h` score `-1.5446` n `46` status `ready` deltaP `-11.0909` edge `-0.0066` maxDD `-0.1878`
- `market_context_high->equity_4h` score `-1.6293` n `63` status `ready` deltaP `-10.2812` edge `-0.0277` maxDD `-3.0116`
- `market_context_high->crypto_alt_1h` score `-1.7295` n `75` status `ready` deltaP `3.1836` edge `-0.0681` maxDD `-4.78`
- `market_context_high->index_1h` score `-1.7873` n `75` status `ready` deltaP `-13.7285` edge `-0.0071` maxDD `-0.3587`
- `news_risk_high->commodity_1h` score `-2.0041` n `46` status `ready` deltaP `-16.2653` edge `-0.0058` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
