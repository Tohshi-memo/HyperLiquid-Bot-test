# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T08:52:26.034008+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6668`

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

- `market_context_high->unknown_4h` score `588.4416` n `79` status `ready` deltaP `2.5452` edge `49.0265` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `38.0749` n `79` status `ready` deltaP `40.8074` edge `3.2289` maxDD `-20.5764`
- `market_context_high->crypto_major_4h` score `16.6446` n `79` status `ready` deltaP `38.1908` edge `1.2215` maxDD `-5.1245`
- `market_context_high->equity_24h` score `16.0932` n `79` status `ready` deltaP `24.277` edge `1.1989` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `14.2507` n `79` status `ready` deltaP `35.0496` edge `2.2724` maxDD `-47.3237`
- `market_context_high->commodity_24h` score `7.2487` n `79` status `ready` deltaP `41.5809` edge `0.4192` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `4.737` n `79` status `ready` deltaP `20.6546` edge `0.8043` maxDD `-19.1083`
- `market_context_high->index_24h` score `4.1957` n `79` status `ready` deltaP `29.1667` edge `0.1552` maxDD `0.0`
- `market_context_high->equity_4h` score `2.3622` n `79` status `ready` deltaP `12.8068` edge `0.2257` maxDD `-3.1386`
- `market_context_high->crypto_major_1h` score `0.9286` n `79` status `ready` deltaP `7.2879` edge `0.2054` maxDD `-8.1286`
- `market_context_high->fx_1h` score `0.6116` n `79` status `ready` deltaP `11.6709` edge `0.0015` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.3522` n `79` status `ready` deltaP `6.1342` edge `0.0647` maxDD `-1.0997`
- `market_context_high->index_4h` score `0.1074` n `79` status `ready` deltaP `2.879` edge `0.0341` maxDD `-0.214`
- `market_context_high->commodity_1h` score `-0.0218` n `79` status `ready` deltaP `7.6423` edge `0.0024` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.0296` n `79` status `ready` deltaP `-1.2734` edge `0.147` maxDD `-8.3848`
- `market_context_high->fx_4h` score `-0.2035` n `79` status `ready` deltaP `8.5` edge `-0.0031` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.2545` n `79` status `ready` deltaP `1.5046` edge `0.0024` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.6182` n `79` status `ready` deltaP `14.2031` edge `0.0335` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7324` n `79` status `ready` deltaP `-1.5576` edge `0.0004` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.668` n `79` status `ready` deltaP `-8.9081` edge `-0.0171` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
