# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T08:22:30.182062+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.9876` n `53` status `ready` deltaP `60.6227` edge `7.5029` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.07` n `53` status `ready` deltaP `54.1316` edge `5.9421` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.6563` n `53` status `ready` deltaP `46.6793` edge `1.5107` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0421` n `53` status `ready` deltaP `35.4378` edge `1.1638` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6269` n `53` status `ready` deltaP `31.8943` edge `0.8359` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.1087` n `53` status `ready` deltaP `34.129` edge `0.3319` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.0902` n `53` status `ready` deltaP `51.7249` edge `0.1769` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.6622` n `53` status `ready` deltaP `40.8508` edge `0.0571` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.131` n `53` status `ready` deltaP `36.0681` edge `0.0247` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.077` n `53` status `ready` deltaP `37.802` edge `0.0227` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9658` n `53` status `ready` deltaP `11.8433` edge `0.2966` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4258` n `53` status `ready` deltaP `4.926` edge `0.1823` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3157` n `53` status `ready` deltaP `20.0414` edge `0.011` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1842` n `53` status `ready` deltaP `16.6648` edge `0.0145` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.3662` n `53` status `ready` deltaP `2.6778` edge `0.0714` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1553` n `53` status `ready` deltaP `5.2254` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2096` n `53` status `ready` deltaP `1.8727` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.7116` n `53` status `ready` deltaP `-6.214` edge `-0.0035` maxDD `-0.7041`
- `news_risk_high->equity_1h` score `-0.7292` n `53` status `ready` deltaP `-2.0506` edge `0.0106` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-1.06` n `53` status `ready` deltaP `-1.9522` edge `0.0163` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
