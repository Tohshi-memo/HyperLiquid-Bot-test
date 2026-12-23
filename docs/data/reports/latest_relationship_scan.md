# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T02:52:41.843903+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->metal_24h` score `-0.4296` n `109` status `ready` deltaP `5.9649` edge `0.0239` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4362` n `123` status `ready` deltaP `1.5396` edge `-0.0021` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7475` n `123` status `ready` deltaP `-4.7709` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8703` n `115` status `ready` deltaP `5.8391` edge `-0.0105` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9575` n `115` status `ready` deltaP `6.6741` edge `0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.3275` n `123` status `ready` deltaP `-3.1656` edge `-0.0079` maxDD `-1.1966`
- `market_context_high->metal_4h` score `-1.7577` n `115` status `ready` deltaP `-1.6092` edge `-0.01` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.9169` n `123` status `ready` deltaP `-11.5744` edge `-0.012` maxDD `-0.9799`
- `market_context_high->index_4h` score `-2.1138` n `115` status `ready` deltaP `-9.7508` edge `-0.0074` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-3.0321` n `109` status `ready` deltaP `-4.1571` edge `-0.1251` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.1633` n `115` status `ready` deltaP `-14.206` edge `-0.114` maxDD `-7.748`
- `market_context_high->crypto_alt_1h` score `-3.3776` n `123` status `ready` deltaP `-8.9005` edge `-0.1261` maxDD `-13.8071`
- `market_context_high->fx_24h` score `-3.8825` n `109` status `ready` deltaP `-1.5466` edge `-0.0107` maxDD `-5.5361`
- `market_context_high->index_24h` score `-3.8869` n `109` status `ready` deltaP `-17.0251` edge `-0.0583` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.247` n `115` status `ready` deltaP `1.7338` edge `-0.2142` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.2447` n `123` status `ready` deltaP `-18.6541` edge `-0.1173` maxDD `-10.2987`
- `market_context_high->crypto_alt_4h` score `-6.1966` n `115` status `ready` deltaP `-1.2593` edge `-0.1993` maxDD `-18.6948`
- `market_context_high->crypto_major_1h` score `-6.5641` n `123` status `ready` deltaP `-12.1732` edge `-0.1569` maxDD `-15.7166`
- `market_context_high->equity_24h` score `-16.3902` n `109` status `ready` deltaP `-21.042` edge `-0.6908` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4122` n `109` status `ready` deltaP `-26.072` edge `-1.5475` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
