# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T00:52:25.263721+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.1971` n `53` status `ready` deltaP `59.7561` edge `7.4428` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2295` n `53` status `ready` deltaP `58.2911` edge `6.011` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.7617` n `53` status `ready` deltaP `47.3725` edge `1.5982` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8727` n `53` status `ready` deltaP `35.2853` edge `1.1507` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8512` n `53` status `ready` deltaP `32.8089` edge `0.8485` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.8289` n `53` status `ready` deltaP `49.2986` edge `0.1713` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.3344` n `53` status `ready` deltaP `28.9297` edge `0.2187` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.6118` n `53` status `ready` deltaP `40.8508` edge `0.0529` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.0979` n `53` status `ready` deltaP `35.8948` edge `0.0231` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0588` n `53` status `ready` deltaP `37.6496` edge `0.0222` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9178` n `53` status `ready` deltaP `12.1427` edge `0.2906` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5073` n `53` status `ready` deltaP `5.9739` edge `0.1821` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1159` n `53` status `ready` deltaP `15.9163` edge `0.0138` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1052` n `53` status `ready` deltaP `18.6695` edge `0.0026` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0059` n `53` status `ready` deltaP `4.6595` edge `0.1115` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2044` n `53` status `ready` deltaP `5.8242` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3294` n `53` status `ready` deltaP `0.6751` edge `-0.0007` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4751` n `53` status `ready` deltaP `-0.4039` edge `0.0208` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6563` n `53` status `ready` deltaP `-5.3158` edge `-0.0024` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.042` n `53` status `ready` deltaP `-1.9522` edge `0.0186` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
