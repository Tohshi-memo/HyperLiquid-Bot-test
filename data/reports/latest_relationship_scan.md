# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T10:52:29.067475+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9031`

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

- `market_context_high->equity_24h` score `1.2471` n `52` status `ready` deltaP `10.6037` edge `0.0529` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4597` n `83` status `ready` deltaP `8.8864` edge `0.0012` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.2537` n `52` status `ready` deltaP `10.9643` edge `-0.0002` maxDD `-0.8958`
- `market_context_high->commodity_24h` score `0.2447` n `52` status `ready` deltaP `28.2052` edge `-0.001` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.0851` n `72` status `ready` deltaP `5.8773` edge `0.0075` maxDD `-0.1673`
- `market_context_high->metal_24h` score `0.0451` n `52` status `ready` deltaP `11.2847` edge `-0.017` maxDD `-0.6914`
- `market_context_high->index_24h` score `0.0018` n `52` status `ready` deltaP `8.3467` edge `-0.0028` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-0.3773` n `83` status `ready` deltaP `0.7449` edge `-0.0017` maxDD `-0.4644`
- `market_context_high->metal_4h` score `-0.4353` n `72` status `ready` deltaP `3.8618` edge `0.0102` maxDD `-0.4441`
- `market_context_high->commodity_1h` score `-0.4539` n `83` status `ready` deltaP `-2.5629` edge `0.006` maxDD `-0.4347`
- `market_context_high->index_1h` score `-0.7437` n `83` status `ready` deltaP `-5.7211` edge `-0.006` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.1685` n `83` status `ready` deltaP `-2.5413` edge `-0.0398` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1331` n `72` status `ready` deltaP `-17.8015` edge `0.003` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.5317` n `83` status `ready` deltaP `-8.4373` edge `-0.0695` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-3.5028` n `72` status `ready` deltaP `-15.8706` edge `-0.1396` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0395` n `72` status `ready` deltaP `-21.2737` edge `-0.02` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.6128` n `83` status `ready` deltaP `-11.325` edge `-0.1386` maxDD `-16.6238`
- `market_context_high->crypto_major_4h` score `-8.5051` n `72` status `ready` deltaP `-7.8083` edge `-0.2062` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.2823` n `72` status `ready` deltaP `-27.8624` edge `-0.5783` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-22.7373` n `52` status `ready` deltaP `-36.0177` edge `-0.7666` maxDD `-56.0448`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
