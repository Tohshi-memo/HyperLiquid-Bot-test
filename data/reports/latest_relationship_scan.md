# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T10:22:28.756198+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8400`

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

- `news_risk_high->unknown_4h` score `914.5069` n `35` status `ready` deltaP `9.8737` edge `76.1503` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `41.8191` n `35` status `ready` deltaP `4.414` edge `3.4726` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `2.0601` n `35` status `ready` deltaP `21.3894` edge `0.0481` maxDD `-0.5216`
- `news_risk_high->metal_1h` score `1.2514` n `35` status `ready` deltaP `18.272` edge `0.004` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `1.0047` n `35` status `ready` deltaP `25.3136` edge `-0.0068` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8487` n `35` status `ready` deltaP `20.7796` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->fx_1h` score `-0.0229` n `35` status `ready` deltaP `3.9863` edge `0.0008` maxDD `-0.0917`
- `market_context_high->commodity_1h` score `-0.2127` n `98` status `ready` deltaP `3.0337` edge `0.008` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `-0.2721` n `35` status `ready` deltaP `0.9713` edge `0.0092` maxDD `-0.0677`
- `news_risk_high->crypto_major_1h` score `-0.4352` n `35` status `ready` deltaP `3.6869` edge `-0.0304` maxDD `-1.6642`
- `market_context_high->commodity_4h` score `-0.5003` n `86` status `ready` deltaP `2.8219` edge `0.018` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5806` n `98` status `ready` deltaP `-0.2994` edge `-0.0037` maxDD `-0.415`
- `news_risk_high->equity_1h` score `-0.6746` n `35` status `ready` deltaP `0.8426` edge `-0.0535` maxDD `-0.7554`
- `market_context_high->metal_1h` score `-1.0524` n `98` status `ready` deltaP `-1.3198` edge `-0.0036` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.1505` n `86` status `ready` deltaP `-6.3847` edge `-0.003` maxDD `-0.4881`
- `news_risk_high->index_4h` score `-1.1716` n `35` status `ready` deltaP `-15.7534` edge `-0.0143` maxDD `-0.1374`
- `news_risk_high->index_1h` score `-1.3142` n `35` status `ready` deltaP `-11.6467` edge `-0.0055` maxDD `-0.11`
- `news_risk_high->commodity_1h` score `-1.4825` n `35` status `ready` deltaP `-19.6193` edge `-0.0065` maxDD `-0.222`
- `market_context_high->index_1h` score `-1.5492` n `98` status `ready` deltaP `-10.8304` edge `-0.0064` maxDD `-0.3732`
- `market_context_high->fx_4h` score `-1.6698` n `86` status `ready` deltaP `-1.1805` edge `-0.004` maxDD `-0.516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
