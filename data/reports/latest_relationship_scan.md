# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T12:07:32.733376+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.2012` n `53` status `ready` deltaP `60.6227` edge `7.5207` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.232` n `53` status `ready` deltaP `51.532` edge `5.8896` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `20.5048` n `53` status `ready` deltaP `44.9462` edge `1.4263` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8311` n `53` status `ready` deltaP `34.6756` edge `1.1513` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2963` n `53` status `ready` deltaP `30.5223` edge `0.8175` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.8879` n `53` status `ready` deltaP `36.7287` edge `0.3795` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.0137` n `53` status `ready` deltaP `50.8583` edge `0.1763` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.7764` n `53` status `ready` deltaP `41.0033` edge `0.0656` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1586` n `53` status `ready` deltaP `36.0681` edge `0.027` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.004` n `53` status `ready` deltaP `37.0398` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9514` n `53` status `ready` deltaP `11.8433` edge `0.2954` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4366` n `53` status `ready` deltaP `5.2254` edge `0.1812` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3669` n `53` status `ready` deltaP `20.6512` edge `0.0112` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1746` n `53` status `ready` deltaP `16.5151` edge `0.0147` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.6627` n `53` status `ready` deltaP `3.7448` edge `0.089` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1589` n `53` status `ready` deltaP `5.2254` edge `0.0053` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1293` n `53` status `ready` deltaP `2.6212` edge `0.003` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5134` n `53` status `ready` deltaP `-1.0027` edge `0.0216` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6672` n `53` status `ready` deltaP `-5.4655` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1124` n `53` status `ready` deltaP `-2.6455` edge `0.0142` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
