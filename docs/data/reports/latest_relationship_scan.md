# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T12:22:28.022643+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `92.1784` n `53` status `ready` deltaP `60.6227` edge `7.5188` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.1605` n `53` status `ready` deltaP `51.3587` edge `5.8848` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `20.3913` n `53` status `ready` deltaP `44.7729` edge `1.418` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7913` n `53` status `ready` deltaP `34.5231` edge `1.149` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2867` n `53` status `ready` deltaP `30.5223` edge `0.8167` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.9365` n `53` status `ready` deltaP `36.902` edge `0.3824` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9962` n `53` status `ready` deltaP `50.685` edge `0.176` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.8066` n `53` status `ready` deltaP `41.1557` edge `0.0671` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1586` n `53` status `ready` deltaP `36.0681` edge `0.027` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.004` n `53` status `ready` deltaP `37.0398` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9502` n `53` status `ready` deltaP `11.8433` edge `0.2953` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4498` n `53` status `ready` deltaP `5.3751` edge `0.1813` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3621` n `53` status `ready` deltaP `20.6512` edge `0.0108` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1938` n `53` status `ready` deltaP `16.6648` edge `0.0153` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.6893` n `53` status `ready` deltaP `3.8973` edge `0.0902` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1589` n `53` status `ready` deltaP `5.2254` edge `0.0053` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1149` n `53` status `ready` deltaP `2.7709` edge `0.0032` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5301` n `53` status `ready` deltaP `-1.1524` edge `0.0212` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6758` n `53` status `ready` deltaP `-5.6152` edge `-0.0029` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1124` n `53` status `ready` deltaP `-2.6455` edge `0.0142` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
