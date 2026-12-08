# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T18:07:29.690847+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.8871` n `53` status `ready` deltaP `59.7561` edge `7.5003` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.9587` n `53` status `ready` deltaP `48.0658` edge `5.8066` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.213` n `53` status `ready` deltaP `42.1732` edge `1.2538` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1763` n `53` status `ready` deltaP `35.2853` edge `1.176` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7325` n `53` status `ready` deltaP `31.8943` edge `0.8447` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4548` n `53` status `ready` deltaP `39.6749` edge `0.4071` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8089` n `53` status `ready` deltaP `48.7786` edge `0.1731` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9542` n `53` status `ready` deltaP `42.0703` edge `0.0733` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.642` n `53` status `ready` deltaP `38.8411` edge `0.0488` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0334` n `53` status `ready` deltaP `37.4972` edge `0.0211` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9778` n `53` status `ready` deltaP `11.8433` edge `0.2976` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.664` n `53` status `ready` deltaP `6.9461` edge `0.1511` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5685` n `53` status `ready` deltaP `5.9739` edge `0.1872` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4561` n `53` status `ready` deltaP `21.8707` edge `0.0105` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2885` n `53` status `ready` deltaP `17.2636` edge `0.0192` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1157` n `53` status `ready` deltaP `4.7763` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1964` n `53` status `ready` deltaP `2.0224` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2831` n `53` status `ready` deltaP `0.1949` edge `0.0328` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6298` n `53` status `ready` deltaP `-4.8667` edge `-0.002` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2051` n `53` status `ready` deltaP `-3.8587` edge `0.0104` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
