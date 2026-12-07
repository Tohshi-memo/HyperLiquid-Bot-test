# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T05:52:26.838969+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6238`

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

- `news_risk_high->crypto_major_24h` score `89.2854` n `53` status `ready` deltaP `53.98` edge `7.322` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.9938` n `53` status `ready` deltaP `56.8396` edge `5.9177` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.6657` n `53` status `ready` deltaP `37.0479` edge `1.0757` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.8329` n `53` status `ready` deltaP `33.9134` edge `1.0732` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0993` n `53` status `ready` deltaP `31.2845` edge `0.796` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9723` n `33` status `ready` deltaP `18.4268` edge `0.4429` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5107` n `33` status `ready` deltaP `18.9122` edge `0.3805` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5765` n `53` status `ready` deltaP `40.5431` edge `0.1253` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2703` n `53` status `ready` deltaP `39.7837` edge `0.0256` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1797` n `53` status `ready` deltaP `37.9545` edge `0.0362` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6659` n `53` status `ready` deltaP `11.3942` edge `0.2746` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.2974` n `53` status `ready` deltaP `23.1328` edge `0.0876` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.2816` n `53` status `ready` deltaP `30.9257` edge `-0.0118` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3747` n `53` status `ready` deltaP `21.1085` edge `0.0088` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3202` n `53` status `ready` deltaP `5.0757` edge `0.1725` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8105` n `53` status `ready` deltaP `12.6229` edge `0.0103` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5194` n `53` status `ready` deltaP `0.5436` edge `0.0984` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.311` n `53` status `ready` deltaP `7.0218` edge `0.006` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.196` n `33` status `ready` deltaP `12.8516` edge `-0.0169` maxDD `-1.1581`
- `market_context_high->fx_1h` score `0.0049` n `33` status `ready` deltaP `5.7068` edge `0.0017` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
