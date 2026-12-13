# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T22:22:30.851239+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10615`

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

- `news_risk_high->unknown_4h` score `702.5447` n `39` status `ready` deltaP `-1.2899` edge `58.5612` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `522.3048` n `52` status `ready` deltaP `2.4306` edge `43.5092` maxDD `0.0`
- `market_context_high->unknown_4h` score `199.9041` n `57` status `ready` deltaP `4.648` edge `16.6382` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `59.1502` n `57` status `ready` deltaP `3.845` edge `4.9106` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.7259` n `52` status `ready` deltaP `30.2083` edge `1.1091` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.0861` n `52` status `ready` deltaP `31.1832` edge `0.992` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.0894` n `52` status `ready` deltaP `15.5982` edge `0.6501` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.038` n `52` status `ready` deltaP `20.9535` edge `0.1605` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7157` n `57` status `ready` deltaP `11.7832` edge `0.2342` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.4579` n `52` status `ready` deltaP `22.4492` edge `0.0939` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.8448` n `57` status `ready` deltaP `5.988` edge `0.4621` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7766` n `57` status `ready` deltaP `16.8191` edge `0.0607` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6868` n `39` status `ready` deltaP `21.9473` edge `0.0284` maxDD `-0.0649`
- `market_context_high->fx_4h` score `1.4905` n `57` status `ready` deltaP `20.6354` edge `0.0178` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4771` n `57` status `ready` deltaP `12.6431` edge `0.0814` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1288` n `52` status `ready` deltaP `23.9851` edge `0.022` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.1238` n `39` status `ready` deltaP `18.453` edge `0.0542` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9175` n `39` status `ready` deltaP `16.182` edge `0.0032` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6201` n `57` status `ready` deltaP `3.5955` edge `0.1234` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.444` n `57` status `ready` deltaP `14.2242` edge `0.0019` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
