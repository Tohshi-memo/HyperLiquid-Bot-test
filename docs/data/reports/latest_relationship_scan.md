# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T05:37:24.389446+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8972`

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

- `market_context_high->commodity_24h` score `3.0882` n `65` status `ready` deltaP `32.8125` edge `0.0386` maxDD `0.0`
- `market_context_high->equity_24h` score `1.9668` n `65` status `ready` deltaP `15.2191` edge `0.0821` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1221` n `65` status `ready` deltaP `15.8307` edge `0.0097` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.4044` n `65` status `ready` deltaP `12.6149` edge `0.0023` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.294` n `92` status `ready` deltaP `9.2163` edge `0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.3753` n `92` status `ready` deltaP `-1.6467` edge `0.0091` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6174` n `92` status `ready` deltaP `-1.8745` edge `-0.0084` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6339` n `92` status `ready` deltaP `-3.6709` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->fx_4h` score `-0.8027` n `91` status `ready` deltaP `-0.1877` edge `-0.0048` maxDD `-1.2008`
- `market_context_high->metal_4h` score `-0.8751` n `91` status `ready` deltaP `-4.1511` edge `-0.0109` maxDD `-0.5561`
- `market_context_high->metal_24h` score `-0.9566` n `65` status `ready` deltaP `3.3307` edge `-0.0401` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.4478` n `91` status `ready` deltaP `-14.7146` edge `0.047` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9571` n `91` status `ready` deltaP `-10.8014` edge `-0.0041` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.01` n `91` status `ready` deltaP `-4.6084` edge `-0.0233` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.1252` n `92` status `ready` deltaP `-4.491` edge `-0.0541` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.4` n `92` status `ready` deltaP `-9.4442` edge `-0.0459` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.219` n `91` status `ready` deltaP `0.6633` edge `0.06` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6202` n `92` status `ready` deltaP `-13.6488` edge `-0.121` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.3308` n `91` status `ready` deltaP `-14.8101` edge `-0.2982` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.8152` n `65` status `ready` deltaP `-31.1672` edge `-0.5095` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
