# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T18:37:27.253289+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.8691` n `53` status `ready` deltaP `59.7561` edge `7.4988` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.8614` n `53` status `ready` deltaP `47.7191` edge `5.8008` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.01` n `53` status `ready` deltaP `41.8266` edge `1.2392` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1435` n `53` status `ready` deltaP `34.9805` edge `1.1753` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7313` n `53` status `ready` deltaP `31.8943` edge `0.8446` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4873` n `53` status `ready` deltaP `40.0216` edge `0.4075` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8065` n `53` status `ready` deltaP `48.7786` edge `0.1729` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9396` n `53` status `ready` deltaP `41.9179` edge `0.0731` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.7057` n `53` status `ready` deltaP `39.1877` edge `0.0518` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0334` n `53` status `ready` deltaP `37.4972` edge `0.0211` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9526` n `53` status `ready` deltaP `11.8433` edge `0.2955` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.6628` n `53` status `ready` deltaP `6.9461` edge `0.151` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5529` n `53` status `ready` deltaP `5.9739` edge `0.1859` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4853` n `53` status `ready` deltaP `22.1756` edge `0.0109` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3005` n `53` status `ready` deltaP `17.4133` edge `0.0192` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1289` n `53` status `ready` deltaP `4.926` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.182` n `53` status `ready` deltaP `2.1721` edge `0.0016` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2831` n `53` status `ready` deltaP `0.1949` edge `0.0328` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6306` n `53` status `ready` deltaP `-4.8667` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2278` n `53` status `ready` deltaP `-4.2053` edge `0.0098` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
