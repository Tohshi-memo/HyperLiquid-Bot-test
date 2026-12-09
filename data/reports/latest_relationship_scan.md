# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T01:07:42.616133+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `90.7751` n `53` status `ready` deltaP `56.2369` edge `7.4311` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.7416` n `53` status `ready` deltaP `43.4715` edge `5.7358` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.5814` n `53` status `ready` deltaP `38.2632` edge `1.1439` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4733` n `53` status `ready` deltaP `33.6085` edge `1.1286` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2459` n `53` status `ready` deltaP `30.5223` edge `0.8133` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4853` n `53` status `ready` deltaP `40.1467` edge `0.4065` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4544` n `53` status `ready` deltaP `45.5778` edge `0.1649` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.5819` n `53` status `ready` deltaP `43.5993` edge `0.0954` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.0475` n `53` status `ready` deltaP `42.8325` edge `0.076` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8135` n `53` status `ready` deltaP `11.0948` edge `0.2889` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.8105` n `53` status `ready` deltaP `34.9057` edge `0.0198` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.4018` n `53` status `ready` deltaP `5.2254` edge `0.1783` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3831` n `53` status `ready` deltaP `18.3115` edge `0.0201` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3629` n `53` status `ready` deltaP `21.2609` edge `0.0068` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0299` n `53` status `ready` deltaP `4.6595` edge `0.1135` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1109` n `53` status `ready` deltaP `4.7763` edge `0.0043` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2826` n `53` status `ready` deltaP `1.1242` edge `0.0002` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3059` n `53` status `ready` deltaP `0.1949` edge `0.0309` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6189` n `53` status `ready` deltaP `-4.717` edge `-0.0016` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.5298` n `53` status `ready` deltaP `-8.6184` edge `0.0005` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
