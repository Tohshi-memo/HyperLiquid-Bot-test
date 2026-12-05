# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T03:07:26.639158+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6332`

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

- `market_context_high->unknown_4h` score `416.0672` n `102` status `ready` deltaP `1.8502` edge `34.6666` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `13.704` n `102` status `ready` deltaP `23.1107` edge `2.3023` maxDD `-42.6228`
- `market_context_high->equity_24h` score `10.9043` n `102` status `ready` deltaP `21.4256` edge `0.7855` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `6.0963` n `102` status `ready` deltaP `23.371` edge `0.9671` maxDD `-17.6401`
- `market_context_high->commodity_24h` score `6.0165` n `102` status `ready` deltaP `41.0131` edge `0.3203` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.3207` n `102` status `ready` deltaP `25.1736` edge `0.1089` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `1.1891` n `102` status `ready` deltaP `11.2596` edge `0.6384` maxDD `-33.5477`
- `market_context_high->fx_1h` score `0.5874` n `102` status `ready` deltaP `11.3684` edge `0.0015` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.0483` n `102` status `ready` deltaP `3.1143` edge `0.1669` maxDD `-11.8508`
- `market_context_high->equity_4h` score `-0.0653` n `102` status `ready` deltaP `2.8126` edge `0.1549` maxDD `-5.2281`
- `market_context_high->commodity_1h` score `-0.3098` n `102` status `ready` deltaP `2.313` edge `0.001` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3325` n `102` status `ready` deltaP `14.277` edge `0.0419` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.555` n `102` status `ready` deltaP `3.8319` edge `-0.0008` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.6406` n `102` status `ready` deltaP `-4.6554` edge `0.0` maxDD `-0.4208`
- `market_context_high->equity_1h` score `-0.908` n `102` status `ready` deltaP `-2.2983` edge `-0.0083` maxDD `-3.7569`
- `market_context_high->crypto_alt_1h` score `-0.9933` n `102` status `ready` deltaP `-0.9569` edge `0.1018` maxDD `-14.1549`
- `market_context_high->commodity_4h` score `-1.016` n `102` status `ready` deltaP `-1.9877` edge `0.0465` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-1.072` n `102` status `ready` deltaP `-8.9585` edge `-0.0152` maxDD `-1.0013`
- `market_context_high->crypto_alt_24h` score `-1.2904` n `102` status `ready` deltaP `18.4946` edge `1.1931` maxDD `-103.8802`
- `market_context_high->index_4h` score `-1.3316` n `102` status `ready` deltaP `-8.2108` edge `0.022` maxDD `-0.7049`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
