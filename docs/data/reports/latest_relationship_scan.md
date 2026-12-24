# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T01:37:33.787568+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10863`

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

- `market_context_high->metal_24h` score `0.1588` n `115` status `ready` deltaP `9.1124` edge `0.0674` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4472` n `141` status `ready` deltaP `3.373` edge `0.0018` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7204` n `141` status `ready` deltaP `-1.9227` edge `-0.0047` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0278` n `140` status `ready` deltaP `0.0566` edge `0.0018` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1957` n `140` status `ready` deltaP `4.9347` edge `-0.0091` maxDD `-2.2082`
- `market_context_high->fx_4h` score `-1.7232` n `140` status `ready` deltaP `-1.3807` edge `-0.0001` maxDD `-1.0771`
- `market_context_high->index_4h` score `-1.8351` n `140` status `ready` deltaP `-6.9643` edge `0.0012` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.8918` n `141` status `ready` deltaP `-5.3117` edge `-0.0152` maxDD `-2.2299`
- `market_context_high->index_24h` score `-1.9507` n `115` status `ready` deltaP `-11.2017` edge `-0.0233` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-3.0076` n `140` status `ready` deltaP `5.1698` edge `-0.1127` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.5975` n `140` status `ready` deltaP `2.2953` edge `-0.1251` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.6159` n `141` status `ready` deltaP `-7.7536` edge `-0.0532` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.7613` n `115` status `ready` deltaP `-0.9511` edge `-0.1058` maxDD `-10.4377`
- `market_context_high->equity_4h` score `-4.0587` n `140` status `ready` deltaP `-9.878` edge `-0.0143` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.3117` n `115` status `ready` deltaP `-5.3231` edge `-0.0228` maxDD `-5.4148`
- `market_context_high->crypto_alt_1h` score `-4.8807` n `141` status `ready` deltaP `-6.367` edge `-0.0975` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.0166` n `141` status `ready` deltaP `-8.3843` edge `-0.1226` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.5543` n `115` status `ready` deltaP `-11.73` edge `-0.2309` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.6091` n `115` status `ready` deltaP `-23.2262` edge `-1.3208` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
