# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T17:37:26.131574+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.9453` n `53` status `ready` deltaP `59.9294` edge `7.504` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.0752` n `53` status `ready` deltaP `48.4124` edge `5.814` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.4399` n `53` status `ready` deltaP `42.5198` edge `1.2704` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1849` n `53` status `ready` deltaP `35.4378` edge `1.1757` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7217` n `53` status `ready` deltaP `31.8943` edge `0.8438` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4662` n `53` status `ready` deltaP `39.8482` edge `0.4069` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8137` n `53` status `ready` deltaP `48.7786` edge `0.1735` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9262` n `53` status `ready` deltaP `41.7655` edge `0.073` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.5981` n `53` status `ready` deltaP `38.6678` edge `0.0463` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0346` n `53` status `ready` deltaP `37.4972` edge `0.0212` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `3.0258` n `53` status `ready` deltaP `11.8433` edge `0.3016` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.6652` n `53` status `ready` deltaP `6.9461` edge `0.1512` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5901` n `53` status `ready` deltaP `5.9739` edge `0.189` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4403` n `53` status `ready` deltaP `21.7183` edge `0.0102` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2897` n `53` status `ready` deltaP `17.2636` edge `0.0193` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.0906` n `53` status `ready` deltaP `4.4769` edge `0.0046` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1844` n `53` status `ready` deltaP `2.1721` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2304` n `53` status `ready` deltaP `0.4943` edge `0.0352` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6213` n `53` status `ready` deltaP `-4.717` edge `-0.0019` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1824` n `53` status `ready` deltaP `-3.512` edge `0.011` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
