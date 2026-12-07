# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T23:37:35.970966+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5916`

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

- `news_risk_high->crypto_major_24h` score `90.9724` n `53` status `ready` deltaP `59.0629` edge `7.4287` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2403` n `53` status `ready` deltaP `58.2911` edge `6.0119` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.5209` n `53` status `ready` deltaP `46.8526` edge `1.5816` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6065` n `53` status `ready` deltaP `34.5231` edge `1.1336` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6297` n `53` status `ready` deltaP `32.1992` edge `0.8341` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.708` n `53` status `ready` deltaP `48.432` edge `0.167` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.0478` n `53` status `ready` deltaP `28.0631` edge `0.2006` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.5124` n `53` status `ready` deltaP `40.0886` edge `0.0497` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.0126` n `53` status `ready` deltaP `35.5482` edge `0.0183` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `2.9954` n `53` status `ready` deltaP `36.8874` edge `0.022` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.865` n `53` status `ready` deltaP `11.993` edge `0.2872` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4773` n `53` status `ready` deltaP `5.6745` edge `0.1816` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.3539` n `53` status `ready` deltaP `4.6595` edge `0.1405` maxDD `-1.3657`
- `news_risk_high->commodity_1h` score `1.0896` n `53` status `ready` deltaP `15.6169` edge `0.0136` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.0834` n `53` status `ready` deltaP `18.517` edge `0.0018` maxDD `-0.1305`
- `news_risk_high->fx_1h` score `0.1924` n `53` status `ready` deltaP `5.6745` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3425` n `53` status `ready` deltaP `0.5254` edge `-0.0008` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4727` n `53` status `ready` deltaP `-0.4039` edge `0.021` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6571` n `53` status `ready` deltaP `-5.3158` edge `-0.0025` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0941` n `53` status `ready` deltaP `-2.8188` edge `0.0177` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
