# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T03:37:27.441076+00:00`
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

- `news_risk_high->unknown_4h` score `778.3006` n `46` status `ready` deltaP `10.0942` edge `64.7983` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `220.8658` n `39` status `ready` deltaP `-2.8312` edge `18.4341` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3927` n `46` status `ready` deltaP `8.214` edge `4.0784` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3579` n `39` status `ready` deltaP `30.0481` edge `0.0` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2637` n `46` status `ready` deltaP `20.2545` edge `0.0049` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.9162` n `64` status `ready` deltaP `10.9756` edge `0.0313` maxDD `-0.2499`
- `news_risk_high->metal_1h` score `0.7938` n `46` status `ready` deltaP `13.3429` edge `0.0029` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4271` n `46` status `ready` deltaP `9.6501` edge `0.0096` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.264` n `46` status `ready` deltaP `11.5191` edge `-0.0098` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.0142` n `76` status `ready` deltaP `4.2153` edge `0.0107` maxDD `-0.3427`
- `market_context_high->fx_4h` score `-0.1026` n `64` status `ready` deltaP `5.7165` edge `-0.0002` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.4897` n `76` status `ready` deltaP `-1.8831` edge `-0.0038` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6009` n `46` status `ready` deltaP `-5.7732` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-1.0501` n `64` status `ready` deltaP `-8.5366` edge `0.0015` maxDD `-0.3373`
- `market_context_high->metal_1h` score `-1.3304` n `76` status `ready` deltaP `-7.5953` edge `-0.0061` maxDD `-0.6639`
- `news_risk_high->index_1h` score `-1.5327` n `46` status `ready` deltaP `-10.9412` edge `-0.0066` maxDD `-0.1878`
- `market_context_high->equity_4h` score `-1.7227` n `64` status `ready` deltaP `-10.8232` edge `-0.0329` maxDD `-3.2641`
- `market_context_high->index_1h` score `-1.8168` n `76` status `ready` deltaP `-14.0876` edge `-0.0071` maxDD `-0.364`
- `market_context_high->crypto_alt_1h` score `-1.8528` n `76` status `ready` deltaP `2.4819` edge `-0.0686` maxDD `-4.8541`
- `news_risk_high->commodity_1h` score `-2.0041` n `46` status `ready` deltaP `-16.2653` edge `-0.0058` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
