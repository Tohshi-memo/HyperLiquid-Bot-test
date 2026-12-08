# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T02:07:25.813619+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5464`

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

- `news_risk_high->crypto_major_24h` score `91.4272` n `53` status `ready` deltaP `60.6227` edge `7.4562` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2031` n `53` status `ready` deltaP `58.2911` edge `6.0088` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.8637` n `53` status `ready` deltaP `47.3725` edge `1.6067` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1737` n `53` status `ready` deltaP `36.0475` edge `1.1707` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.1006` n `53` status `ready` deltaP `33.5711` edge `0.8642` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.939` n `53` status `ready` deltaP `50.1651` edge `0.1747` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.6449` n `53` status `ready` deltaP `29.7963` edge `0.2388` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.7124` n `53` status `ready` deltaP `41.613` edge `0.0562` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1087` n `53` status `ready` deltaP `35.8948` edge `0.024` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0737` n `53` status `ready` deltaP `12.5918` edge `0.3006` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.644` n `53` status `ready` deltaP `6.423` edge `0.1905` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1327` n `53` status `ready` deltaP `16.066` edge `0.0142` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1318` n `53` status `ready` deltaP `18.8219` edge `0.0038` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.9423` n `53` status `ready` deltaP `4.6595` edge `0.1062` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2164` n `53` status `ready` deltaP `5.9739` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3497` n `53` status `ready` deltaP `0.5254` edge `-0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4235` n `53` status `ready` deltaP `-0.2542` edge `0.0241` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.629` n `53` status `ready` deltaP `-4.8667` edge `-0.0019` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0201` n `53` status `ready` deltaP `-1.6056` edge `0.0191` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
