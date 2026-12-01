# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T08:07:32.598387+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7964`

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

- `market_context_high->commodity_24h` score `1.3986` n `92` status `ready` deltaP `24.6301` edge `0.0447` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3164` n `116` status `ready` deltaP `10.2313` edge `0.0007` maxDD `-0.2674`
- `market_context_high->index_24h` score `-0.1189` n `92` status `ready` deltaP `5.5329` edge `0.0059` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2288` n `116` status `ready` deltaP `6.5496` edge `-0.002` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5107` n `116` status `ready` deltaP `-1.9461` edge `-0.0013` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5937` n `116` status `ready` deltaP `-2.2455` edge `-0.005` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6514` n `116` status `ready` deltaP `10.9651` edge `0.3205` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.8328` n `92` status `ready` deltaP `10.2355` edge `0.0047` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.8593` n `116` status `ready` deltaP `-0.6298` edge `-0.0129` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-0.8767` n `116` status `ready` deltaP `-5.9209` edge `-0.0102` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-1.1434` n `116` status `ready` deltaP `0.8516` edge `0.0514` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.524` n `116` status `ready` deltaP `-12.5263` edge `0.0227` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5444` n `116` status `ready` deltaP `-4.7956` edge `0.0328` maxDD `-13.2394`
- `market_context_high->equity_24h` score `-1.5794` n `92` status `ready` deltaP `8.1371` edge `-0.1662` maxDD `-0.2397`
- `market_context_high->index_4h` score `-1.6787` n `116` status `ready` deltaP `-7.0069` edge `0.0063` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.1522` n `116` status `ready` deltaP `-9.3829` edge `-0.0236` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.6076` n `116` status `ready` deltaP `-7.0876` edge `-0.0307` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.4433` n `92` status `ready` deltaP `-6.9746` edge `-0.2135` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.3872` n `116` status `ready` deltaP `-1.5664` edge `-0.0091` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.9665` n `92` status `ready` deltaP `-18.5915` edge `-0.3929` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
