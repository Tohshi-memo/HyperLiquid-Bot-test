# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T02:37:30.721014+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8415`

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

- `news_risk_high->unknown_4h` score `772.3772` n `46` status `ready` deltaP `9.9417` edge `64.3057` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.4358` n `39` status `ready` deltaP `-2.8312` edge `18.4816` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5631` n `46` status `ready` deltaP `8.5134` edge `4.0906` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3085` n `39` status `ready` deltaP `29.3537` edge `-0.0017` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `1.3035` n `60` status `ready` deltaP `14.5326` edge `0.0357` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7675` n `46` status `ready` deltaP `13.0435` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.4015` n `72` status `ready` deltaP `6.986` edge `0.012` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `0.3881` n `46` status `ready` deltaP `9.1928` edge `0.0094` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.23` n `46` status `ready` deltaP `10.9094` edge `-0.0101` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1373` n `60` status `ready` deltaP `9.6748` edge `0.0` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.4181` n `72` status `ready` deltaP `-0.4907` edge `-0.0039` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.5923` n `46` status `ready` deltaP `-5.6235` edge `0.0002` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.9076` n `60` status `ready` deltaP `-6.2296` edge `0.0035` maxDD `-0.2659`
- `market_context_high->metal_1h` score `-0.9995` n `72` status `ready` deltaP `-5.5556` edge `-0.0056` maxDD `-0.5858`
- `market_context_high->crypto_alt_1h` score `-1.0688` n `72` status `ready` deltaP `5.4059` edge `-0.0516` maxDD `-3.5473`
- `market_context_high->equity_4h` score `-1.3611` n `60` status `ready` deltaP `-8.5162` edge `-0.0129` maxDD `-2.386`
- `news_risk_high->index_1h` score `-1.5458` n `46` status `ready` deltaP `-11.0909` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.6513` n `72` status `ready` deltaP `-12.1174` edge `-0.0069` maxDD `-0.3276`
- `news_risk_high->commodity_1h` score `-2.0281` n `46` status `ready` deltaP `-16.5647` edge `-0.0058` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
