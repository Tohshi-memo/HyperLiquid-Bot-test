# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T16:52:35.586561+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.9429` n `53` status `ready` deltaP `59.9294` edge `7.5038` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.2152` n `53` status `ready` deltaP `48.9323` edge `5.8222` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.7623` n `53` status `ready` deltaP `43.0398` edge `1.2938` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0825` n `53` status `ready` deltaP `35.1329` edge `1.1692` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6459` n `53` status `ready` deltaP `31.7419` edge `0.8385` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4325` n `53` status `ready` deltaP `39.5016` edge `0.4064` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8613` n `53` status `ready` deltaP `49.2986` edge `0.174` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9092` n `53` status `ready` deltaP `41.613` edge `0.0726` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.5272` n `53` status `ready` deltaP `38.3212` edge `0.0427` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0726` n `53` status `ready` deltaP `12.1427` edge `0.3035` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.037` n `53` status `ready` deltaP `37.4972` edge `0.0214` maxDD `-0.1304`
- `news_risk_high->equity_4h` score `1.5772` n `53` status `ready` deltaP `6.6412` edge `0.1459` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5589` n `53` status `ready` deltaP `5.6745` edge `0.1884` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4233` n `53` status `ready` deltaP `21.5658` edge `0.0098` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3304` n `53` status `ready` deltaP `17.7127` edge `0.0197` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.0666` n `53` status `ready` deltaP `4.1775` edge `0.0046` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1964` n `53` status `ready` deltaP `2.0224` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2052` n `53` status `ready` deltaP `0.4943` edge `0.0373` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6127` n `53` status `ready` deltaP `-4.5673` edge `-0.0018` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1491` n `53` status `ready` deltaP `-2.9921` edge `0.0118` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
