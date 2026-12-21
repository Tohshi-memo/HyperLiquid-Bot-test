# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T13:22:31.765385+00:00`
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

- `market_context_high->commodity_4h` score `-0.1161` n `103` status `ready` deltaP `10.9164` edge `0.0185` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2468` n `103` status `ready` deltaP `1.3066` edge `0.0056` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5871` n `103` status `ready` deltaP `0.3357` edge `-0.0022` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7026` n `103` status `ready` deltaP `-1.7557` edge `-0.0038` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8371` n `103` status `ready` deltaP `3.4144` edge `-0.0028` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0965` n `100` status `ready` deltaP `0.114` edge `-0.001` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.1117` n `100` status `ready` deltaP `4.8048` edge `-0.0747` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.303` n `103` status `ready` deltaP `-4.5613` edge `-0.0109` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5664` n `103` status `ready` deltaP `-2.0508` edge `-0.0573` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5749` n `103` status `ready` deltaP `-13.4353` edge `-0.0086` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6001` n `103` status `ready` deltaP `-11.3191` edge `-0.007` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6224` n `103` status `ready` deltaP `-3.3981` edge `-0.0653` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.235` n `103` status `ready` deltaP `-13.2696` edge `-0.0706` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.632` n `103` status `ready` deltaP `-18.3859` edge `-0.1457` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8651` n `103` status `ready` deltaP `-4.73` edge `-0.1563` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.0736` n `100` status `ready` deltaP `-17.9033` edge `-0.068` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.4551` n `100` status `ready` deltaP `-6.5509` edge `-0.0411` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6172` n `103` status `ready` deltaP `1.2077` edge `-0.1343` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.8492` n `100` status `ready` deltaP `-29.5026` edge `-1.0044` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.6221` n `100` status `ready` deltaP `-23.8411` edge `-1.3642` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
