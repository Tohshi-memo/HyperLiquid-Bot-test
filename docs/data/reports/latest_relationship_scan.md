# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T09:22:26.709724+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.1832` n `53` status `ready` deltaP `60.6227` edge `7.5192` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.9365` n `53` status `ready` deltaP `53.4384` edge `5.9356` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.4667` n `53` status `ready` deltaP `46.6793` edge `1.4949` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0601` n `53` status `ready` deltaP `35.4378` edge `1.1653` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5885` n `53` status `ready` deltaP `31.8943` edge `0.8327` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.3202` n `53` status `ready` deltaP `34.8222` edge `0.3449` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.1065` n `53` status `ready` deltaP `51.8982` edge `0.1771` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.6514` n `53` status `ready` deltaP `40.8508` edge `0.0562` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1502` n `53` status `ready` deltaP `36.0681` edge `0.0263` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0526` n `53` status `ready` deltaP `37.4972` edge `0.0227` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9622` n `53` status `ready` deltaP `11.8433` edge `0.2963` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4114` n `53` status `ready` deltaP `4.926` edge `0.1811` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3679` n `53` status `ready` deltaP `20.4987` edge `0.0123` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1519` n `53` status `ready` deltaP `16.3654` edge `0.0138` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.4598` n `53` status `ready` deltaP `2.6778` edge `0.0792` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1948` n `53` status `ready` deltaP `5.6745` edge `0.0053` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1928` n `53` status `ready` deltaP `2.0224` edge `0.0017` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6788` n `53` status `ready` deltaP `-1.7512` edge `0.0128` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6952` n `53` status `ready` deltaP `-5.9146` edge `-0.0034` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0925` n `53` status `ready` deltaP `-2.4722` edge `0.0156` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
