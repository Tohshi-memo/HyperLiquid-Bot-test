# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T02:52:31.095079+00:00`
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

- `news_risk_high->unknown_4h` score `775.411` n `46` status `ready` deltaP `10.0942` edge `64.5575` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.3374` n `39` status `ready` deltaP `-2.8312` edge `18.4734` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5799` n `46` status `ready` deltaP `8.5134` edge `4.092` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3214` n `39` status `ready` deltaP `29.5273` edge `-0.0012` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2637` n `46` status `ready` deltaP `20.2545` edge `0.0049` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.2151` n `61` status `ready` deltaP `13.5921` edge `0.0346` maxDD `-0.2499`
- `news_risk_high->metal_1h` score `0.7807` n `46` status `ready` deltaP `13.1932` edge `0.0028` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4003` n `46` status `ready` deltaP `9.3452` edge `0.0094` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `0.3339` n `73` status `ready` deltaP `6.1869` edge `0.0117` maxDD `-0.3427`
- `news_risk_high->commodity_4h` score `0.2379` n `46` status `ready` deltaP `11.0618` edge `-0.0101` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.0825` n `61` status `ready` deltaP `8.6366` edge `-0.0001` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.4527` n `73` status `ready` deltaP `-1.1566` edge `-0.0039` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.5923` n `46` status `ready` deltaP `-5.6235` edge `0.0002` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.944` n `61` status `ready` deltaP `-6.8423` edge `0.003` maxDD `-0.2732`
- `market_context_high->metal_1h` score `-1.0374` n `73` status `ready` deltaP `-6.0147` edge `-0.0056` maxDD `-0.5932`
- `market_context_high->crypto_alt_1h` score `-1.2692` n `73` status `ready` deltaP `4.6448` edge `-0.0582` maxDD `-3.9491`
- `market_context_high->equity_4h` score `-1.4401` n `61` status `ready` deltaP `-9.1289` edge `-0.0172` maxDD `-2.5255`
- `news_risk_high->index_1h` score `-1.5458` n `46` status `ready` deltaP `-11.0909` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.6983` n `73` status `ready` deltaP `-12.6692` edge `-0.007` maxDD `-0.3383`
- `news_risk_high->commodity_1h` score `-2.0281` n `46` status `ready` deltaP `-16.5647` edge `-0.0058` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
