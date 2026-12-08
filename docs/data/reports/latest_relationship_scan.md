# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T02:52:31.474410+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6195`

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

- `news_risk_high->crypto_major_24h` score `91.492` n `53` status `ready` deltaP `60.6227` edge `7.4616` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.0799` n `53` status `ready` deltaP `57.7711` edge `6.002` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.8121` n `53` status `ready` deltaP `47.3725` edge `1.6024` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2255` n `53` status `ready` deltaP `36.2` edge `1.174` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.0702` n `53` status `ready` deltaP `33.2662` edge `0.8637` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.9926` n `53` status `ready` deltaP `50.685` edge `0.1757` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.8389` n `53` status `ready` deltaP `30.3162` edge `0.2515` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.773` n `53` status `ready` deltaP `42.0703` edge `0.0582` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.0912` n `53` status `ready` deltaP `35.7215` edge `0.0237` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0869` n `53` status `ready` deltaP `12.5918` edge `0.3017` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.65` n `53` status `ready` deltaP `6.423` edge `0.191` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1663` n `53` status `ready` deltaP `16.3654` edge `0.015` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.139` n `53` status `ready` deltaP `18.8219` edge `0.0044` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.8169` n `53` status `ready` deltaP `4.2022` edge `0.0988` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1792` n `53` status `ready` deltaP `5.5248` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3354` n `53` status `ready` deltaP `0.6751` edge `-0.0012` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4703` n `53` status `ready` deltaP `-0.4039` edge `0.0212` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6399` n `53` status `ready` deltaP `-5.0164` edge `-0.0023` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0193` n `53` status `ready` deltaP `-1.6056` edge `0.0192` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
