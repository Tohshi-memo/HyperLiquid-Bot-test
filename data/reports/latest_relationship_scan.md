# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T18:22:50.997495+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.8835` n `53` status `ready` deltaP `59.7561` edge `7.5` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.9088` n `53` status `ready` deltaP `47.8925` edge `5.8036` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.1091` n `53` status `ready` deltaP `41.9999` edge `1.2463` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1629` n `53` status `ready` deltaP `35.1329` edge `1.1759` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7289` n `53` status `ready` deltaP `31.8943` edge `0.8444` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4698` n `53` status `ready` deltaP `39.8482` edge `0.4072` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8077` n `53` status `ready` deltaP `48.7786` edge `0.173` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9408` n `53` status `ready` deltaP `41.9179` edge `0.0732` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.6727` n `53` status `ready` deltaP `39.0144` edge `0.0502` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0334` n `53` status `ready` deltaP `37.4972` edge `0.0211` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9622` n `53` status `ready` deltaP `11.8433` edge `0.2963` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.6664` n `53` status `ready` deltaP `6.9461` edge `0.1513` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5565` n `53` status `ready` deltaP `5.9739` edge `0.1862` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4695` n `53` status `ready` deltaP `22.0231` edge `0.0106` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2885` n `53` status `ready` deltaP `17.2636` edge `0.0192` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1169` n `53` status `ready` deltaP `4.7763` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1952` n `53` status `ready` deltaP `2.0224` edge `0.0015` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2867` n `53` status `ready` deltaP `0.1949` edge `0.0325` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6306` n `53` status `ready` deltaP `-4.8667` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2165` n `53` status `ready` deltaP `-4.032` edge `0.0101` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
