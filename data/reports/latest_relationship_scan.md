# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T13:07:33.907500+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8950`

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

- `market_context_high->commodity_4h` score `-0.0967` n `103` status `ready` deltaP `11.0688` edge `0.0191` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2374` n `103` status `ready` deltaP `1.4563` edge `0.0058` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5964` n `103` status `ready` deltaP `0.186` edge `-0.0024` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6895` n `103` status `ready` deltaP `-1.606` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8284` n `103` status `ready` deltaP `3.5668` edge `-0.0027` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0965` n `100` status `ready` deltaP `0.114` edge `-0.001` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.0973` n `100` status `ready` deltaP `4.9775` edge `-0.074` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3007` n `103` status `ready` deltaP `-4.5613` edge `-0.0106` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5781` n `103` status `ready` deltaP `-2.2005` edge `-0.0578` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5844` n `103` status `ready` deltaP `-13.5878` edge `-0.0088` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6001` n `103` status `ready` deltaP `-11.3191` edge `-0.007` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.626` n `103` status `ready` deltaP `-3.3981` edge `-0.0656` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.217` n `103` status `ready` deltaP `-13.1199` edge `-0.0701` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.654` n `103` status `ready` deltaP `-18.5383` edge `-0.1475` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.884` n `103` status `ready` deltaP `-4.8825` edge `-0.1577` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.055` n `100` status `ready` deltaP `-17.7306` edge `-0.0676` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.4737` n `100` status `ready` deltaP `-6.7237` edge `-0.0415` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6474` n `103` status `ready` deltaP `1.0552` edge `-0.1358` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.8006` n `100` status `ready` deltaP `-29.3299` edge `-1.0015` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.6393` n `100` status `ready` deltaP `-23.8411` edge `-1.3664` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
