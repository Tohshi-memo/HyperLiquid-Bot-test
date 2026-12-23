# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T01:52:32.265662+00:00`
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

- `market_context_high->fx_1h` score `-0.4553` n `119` status `ready` deltaP `1.3762` edge `-0.0026` maxDD `-0.5612`
- `market_context_high->metal_24h` score `-0.4857` n `109` status `ready` deltaP `5.4441` edge `0.0227` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6679` n `119` status `ready` deltaP `-3.6897` edge `-0.0077` maxDD `-0.9328`
- `market_context_high->commodity_4h` score `-0.8933` n `115` status `ready` deltaP `5.6867` edge `-0.0114` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9271` n `115` status `ready` deltaP `6.979` edge `0.0035` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.4605` n `119` status `ready` deltaP `-4.5879` edge `-0.0095` maxDD `-1.1966`
- `market_context_high->index_1h` score `-1.6622` n `119` status `ready` deltaP `-10.8615` edge `-0.0112` maxDD `-0.7256`
- `market_context_high->metal_4h` score `-1.7759` n `115` status `ready` deltaP `-1.7616` edge `-0.0105` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1841` n `115` status `ready` deltaP `-10.3606` edge `-0.0092` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.9218` n `119` status `ready` deltaP `-8.1329` edge `-0.1183` maxDD `-11.4988`
- `market_context_high->commodity_24h` score `-3.0537` n `109` status `ready` deltaP `-4.1571` edge `-0.1269` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.3487` n `115` status `ready` deltaP `-14.8158` edge `-0.1337` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.809` n `109` status `ready` deltaP `-0.8521` edge `-0.0092` maxDD `-5.5361`
- `market_context_high->index_24h` score `-3.9953` n `109` status `ready` deltaP `-17.7195` edge `-0.0627` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.4909` n `115` status `ready` deltaP `1.1241` edge `-0.2414` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-4.7309` n `119` status `ready` deltaP `-18.0232` edge `-0.1074` maxDD `-8.0013`
- `market_context_high->crypto_major_1h` score `-5.68` n `119` status `ready` deltaP `-11.3106` edge `-0.1428` maxDD `-12.7437`
- `market_context_high->crypto_alt_4h` score `-6.5105` n `115` status `ready` deltaP `-1.869` edge `-0.2214` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.0338` n `109` status `ready` deltaP `-21.7364` edge `-0.7398` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.3552` n `109` status `ready` deltaP `-26.072` edge `-1.5402` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
