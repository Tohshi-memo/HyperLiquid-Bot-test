# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T08:52:29.618741+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8089`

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

- `news_risk_high->unknown_4h` score `895.4473` n `41` status `ready` deltaP `10.5183` edge `74.5577` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `26.2182` n `41` status `ready` deltaP `6.7731` edge `2.1568` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.2189` n `41` status `ready` deltaP `19.6646` edge `0.0051` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1632` n `34` status `ready` deltaP `27.1752` edge `-0.0058` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.6652` n `41` status `ready` deltaP `11.1253` edge `0.0028` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.5535` n `41` status `ready` deltaP `16.9207` edge `-0.0087` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `0.2976` n `41` status `ready` deltaP `7.9268` edge `0.0103` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `-0.2082` n `92` status `ready` deltaP `3.0005` edge `0.0086` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.4166` n `41` status `ready` deltaP `-3.5088` edge `0.0003` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.4168` n `41` status `ready` deltaP `11.2805` edge `-0.0504` maxDD `-3.9262`
- `market_context_high->commodity_4h` score `-0.5078` n `80` status `ready` deltaP `2.378` edge `0.02` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5459` n `92` status `ready` deltaP `0.1497` edge `-0.0038` maxDD `-0.415`
- `news_risk_high->commodity_1h` score `-1.093` n `41` status `ready` deltaP `-12.3229` edge `-0.0052` maxDD `-0.222`
- `market_context_high->metal_1h` score `-1.1148` n `92` status `ready` deltaP `-2.0242` edge `-0.0041` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.1888` n `80` status `ready` deltaP `-7.2866` edge `-0.0019` maxDD `-0.4881`
- `market_context_high->index_1h` score `-1.3327` n `92` status `ready` deltaP `-8.1684` edge `-0.0061` maxDD `-0.3732`
- `news_risk_high->index_4h` score `-1.4815` n `41` status `ready` deltaP `-20.5793` edge `-0.0164` maxDD `-0.2403`
- `market_context_high->crypto_alt_1h` score `-1.6062` n `92` status `ready` deltaP `1.8745` edge `-0.044` maxDD `-4.8541`
- `market_context_high->fx_4h` score `-1.7655` n `80` status `ready` deltaP `-2.2561` edge `-0.0048` maxDD `-0.516`
- `news_risk_high->index_1h` score `-2.0658` n `41` status `ready` deltaP `-17.5004` edge `-0.0073` maxDD `-0.1878`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
