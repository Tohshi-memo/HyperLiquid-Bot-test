# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T09:22:29.184486+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8038`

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

- `market_context_high->commodity_24h` score `1.4878` n `92` status `ready` deltaP `25.3246` edge `0.0475` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3258` n `116` status `ready` deltaP `10.381` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2272` n `116` status `ready` deltaP `6.5496` edge `-0.0018` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.2508` n `92` status `ready` deltaP `4.6648` edge `0.0007` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.5574` n `116` status `ready` deltaP `-2.6946` edge `-0.0023` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5719` n `116` status `ready` deltaP `-1.9461` edge `-0.0042` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6709` n `116` status `ready` deltaP `10.9651` edge `0.318` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.7798` n `92` status `ready` deltaP `11.1036` edge `0.0057` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9257` n `116` status `ready` deltaP `-6.6694` edge `-0.0115` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.9707` n `116` status `ready` deltaP `-1.3783` edge `-0.0222` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.2302` n `116` status `ready` deltaP `0.6991` edge `0.0413` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5122` n `116` status `ready` deltaP `-12.3739` edge `0.0232` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6091` n `116` status `ready` deltaP `-5.2447` edge `0.0275` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.6904` n `116` status `ready` deltaP `-7.0069` edge `0.0048` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.1898` n `116` status `ready` deltaP `-9.6878` edge `-0.0247` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-2.3568` n `92` status `ready` deltaP `7.269` edge `-0.2252` maxDD `-0.2397`
- `market_context_high->crypto_alt_1h` score `-2.6778` n `116` status `ready` deltaP `-7.5367` edge `-0.0367` maxDD `-16.8423`
- `market_context_high->unknown_4h` score `-2.743` n `116` status `ready` deltaP `0.8674` edge `-0.2277` maxDD `-0.2001`
- `market_context_high->metal_24h` score `-3.5018` n `92` status `ready` deltaP `-6.9746` edge `-0.221` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.4692` n `116` status `ready` deltaP `-1.7188` edge `-0.0186` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
