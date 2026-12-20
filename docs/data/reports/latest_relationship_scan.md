# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T04:22:41.516133+00:00`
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

- `news_risk_high->unknown_4h` score `784.1698` n `46` status `ready` deltaP `10.0942` edge `65.2874` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `220.441` n `39` status `ready` deltaP `-2.8312` edge `18.3987` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3531` n `46` status `ready` deltaP `8.214` edge `4.0751` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3943` n `39` status `ready` deltaP `30.5689` edge `0.0012` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.8178` n `46` status `ready` deltaP `13.6423` edge `0.0029` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.5343` n `67` status `ready` deltaP `8.482` edge `0.0286` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.4672` n `46` status `ready` deltaP `10.1074` edge `0.0099` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2807` n `46` status `ready` deltaP `11.824` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.1476` n `79` status `ready` deltaP `3.5322` edge `0.0101` maxDD `-0.3427`
- `market_context_high->fx_4h` score `-0.5301` n `67` status `ready` deltaP `3.0579` edge `-0.001` maxDD `-0.4183`
- `news_risk_high->fx_1h` score `-0.5845` n `46` status `ready` deltaP `-5.4738` edge `0.0002` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.8794` n `79` status `ready` deltaP `-3.3825` edge `-0.0043` maxDD `-0.3812`
- `market_context_high->index_4h` score `-1.1456` n `67` status `ready` deltaP `-10.0383` edge `0.0002` maxDD `-0.4118`
- `news_risk_high->index_1h` score `-1.5075` n `46` status `ready` deltaP `-10.6418` edge `-0.0065` maxDD `-0.1878`
- `market_context_high->crypto_alt_1h` score `-1.5648` n `79` status `ready` deltaP `4.131` edge `-0.0556` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.5881` n `79` status `ready` deltaP `-8.8949` edge `-0.0061` maxDD `-0.6888`
- `market_context_high->index_1h` score `-1.8065` n `79` status `ready` deltaP `-13.9714` edge `-0.0069` maxDD `-0.3732`
- `market_context_high->equity_4h` score `-1.9889` n `67` status `ready` deltaP `-12.3249` edge `-0.0472` maxDD `-4.0498`
- `news_risk_high->commodity_1h` score `-1.9909` n `46` status `ready` deltaP `-16.1156` edge `-0.0057` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
