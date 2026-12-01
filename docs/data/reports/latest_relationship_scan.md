# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T07:37:40.647078+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7984`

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

- `market_context_high->commodity_24h` score `1.3624` n `92` status `ready` deltaP `24.2829` edge `0.044` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3172` n `116` status `ready` deltaP `10.2313` edge `0.0008` maxDD `-0.2674`
- `market_context_high->index_24h` score `-0.0624` n `92` status `ready` deltaP `5.8801` edge `0.0083` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2296` n `116` status `ready` deltaP `6.5496` edge `-0.0021` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.4928` n `116` status `ready` deltaP `-1.6467` edge `-0.001` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5937` n `116` status `ready` deltaP `-2.2455` edge `-0.005` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6421` n `116` status `ready` deltaP `10.9651` edge `0.3217` maxDD `-24.836`
- `market_context_high->equity_1h` score `-0.8234` n `116` status `ready` deltaP `-0.3304` edge `-0.0103` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-0.854` n `92` status `ready` deltaP `9.8883` edge `0.0043` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.865` n `116` status `ready` deltaP `-5.7712` edge `-0.0097` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-1.1052` n `116` status `ready` deltaP `0.8516` edge `0.0563` maxDD `-6.9605`
- `market_context_high->equity_24h` score `-1.2372` n `92` status `ready` deltaP `8.4843` edge `-0.14` maxDD `-0.2397`
- `market_context_high->crypto_major_1h` score `-1.521` n `116` status `ready` deltaP `-4.4962` edge `0.0338` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5248` n `116` status `ready` deltaP `-12.5263` edge `0.0226` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6732` n `116` status `ready` deltaP `-7.0069` edge `0.007` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.1182` n `116` status `ready` deltaP `-9.078` edge `-0.0228` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5812` n `116` status `ready` deltaP `-6.7882` edge `-0.0293` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.4184` n `92` status `ready` deltaP `-6.9746` edge `-0.2103` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.3583` n `116` status `ready` deltaP `-1.5664` edge `-0.0054` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.8002` n `92` status `ready` deltaP `-18.2443` edge `-0.3739` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
