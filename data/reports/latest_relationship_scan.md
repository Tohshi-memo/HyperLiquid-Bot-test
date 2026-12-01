# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T05:37:24.570542+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7974`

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

- `market_context_high->commodity_24h` score `1.1505` n `92` status `ready` deltaP `22.894` edge `0.0356` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3343` n `116` status `ready` deltaP `10.5307` edge `0.001` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.1555` n `92` status `ready` deltaP `7.269` edge `0.0172` maxDD `-0.2158`
- `market_context_high->equity_24h` score `-0.0149` n `92` status `ready` deltaP `9.8732` edge `-0.0474` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.2509` n `116` status `ready` deltaP `6.2447` edge `-0.0028` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.4881` n `116` status `ready` deltaP `11.27` edge `0.3394` maxDD `-24.836`
- `market_context_high->index_1h` score `-0.5021` n `116` status `ready` deltaP `-1.7964` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6046` n `116` status `ready` deltaP `-2.3952` edge `-0.0054` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8439` n `116` status `ready` deltaP `-5.4718` edge `-0.009` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8468` n `116` status `ready` deltaP `-0.4801` edge `-0.0123` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-0.948` n `92` status `ready` deltaP `8.4994` edge `0.0015` maxDD `-5.0429`
- `market_context_high->equity_4h` score `-0.9725` n `116` status `ready` deltaP `1.004` edge `0.0723` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-1.5093` n `116` status `ready` deltaP `-4.4962` edge `0.0353` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.517` n `116` status `ready` deltaP `-12.5263` edge `0.0236` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6481` n `116` status `ready` deltaP `-6.8545` edge `0.0092` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9595` n `116` status `ready` deltaP `-7.8585` edge `-0.0177` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5562` n `116` status `ready` deltaP `-6.6385` edge `-0.0271` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.3404` n `92` status `ready` deltaP `-6.9746` edge `-0.2003` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.1678` n `116` status `ready` deltaP `-1.2615` edge `0.017` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.2179` n `92` status `ready` deltaP `-16.8554` edge `-0.3085` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
