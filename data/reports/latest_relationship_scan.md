# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T22:37:32.240529+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5980`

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

- `news_risk_high->crypto_major_24h` score `90.9189` n `53` status `ready` deltaP `58.8896` edge `7.4254` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2751` n `53` status `ready` deltaP `58.2911` edge `6.0148` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.3377` n `53` status `ready` deltaP `46.3327` edge `1.5698` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4142` n `53` status `ready` deltaP `33.9795` edge `1.1212` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4661` n `53` status `ready` deltaP `31.9692` edge `0.822` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6165` n `53` status `ready` deltaP `47.7388` edge `0.164` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.8244` n `53` status `ready` deltaP `27.3699` edge `0.1866` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.4476` n `53` status `ready` deltaP `39.548` edge `0.0479` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `2.9584` n `53` status `ready` deltaP `35.2016` edge `0.0161` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `2.9502` n `53` status `ready` deltaP `36.3517` edge `0.0218` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8698` n `53` status `ready` deltaP `12.1427` edge `0.2866` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.4964` n `53` status `ready` deltaP `4.5806` edge `0.1529` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.4389` n `53` status `ready` deltaP `5.5248` edge `0.1794` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1269` n `53` status `ready` deltaP `18.911` edge `0.0028` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0776` n `53` status `ready` deltaP `15.4672` edge `0.0136` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1673` n `53` status `ready` deltaP `5.3751` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2982` n `53` status `ready` deltaP `0.9745` edge `-0.0001` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4703` n `53` status `ready` deltaP `-0.2542` edge `0.0202` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6579` n `53` status `ready` deltaP `-5.3158` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1356` n `53` status `ready` deltaP `-3.512` edge `0.017` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
