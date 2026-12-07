# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T06:37:25.520166+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6519`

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

- `news_risk_high->crypto_major_24h` score `89.0022` n `53` status `ready` deltaP `53.98` edge `7.2984` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.7946` n `53` status `ready` deltaP `56.8396` edge `5.9011` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.7806` n `53` status `ready` deltaP `37.5688` edge `1.0818` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.7256` n `53` status `ready` deltaP `33.4561` edge `1.0673` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0571` n `53` status `ready` deltaP `31.1321` edge `0.7935` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9687` n `33` status `ready` deltaP `18.4268` edge `0.4426` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5323` n `33` status `ready` deltaP `19.0619` edge `0.3813` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5813` n `53` status `ready` deltaP `40.5431` edge `0.1257` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2959` n `53` status `ready` deltaP `40.0886` edge `0.0257` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1639` n `53` status `ready` deltaP `37.802` edge `0.0359` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6623` n `53` status `ready` deltaP `11.3942` edge `0.2743` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.2329` n `53` status `ready` deltaP `22.612` edge `0.0857` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.2099` n `53` status `ready` deltaP `30.4049` edge `-0.0143` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3529` n `53` status `ready` deltaP `20.9561` edge `0.008` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3418` n `53` status `ready` deltaP `5.2254` edge `0.1733` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8236` n `53` status `ready` deltaP `12.7726` edge `0.0104` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5494` n `53` status `ready` deltaP `0.5436` edge `0.1009` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.3254` n `53` status `ready` deltaP `7.1715` edge `0.0062` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.2046` n `33` status `ready` deltaP `13.0013` edge `-0.0168` maxDD `-1.1581`
- `market_context_high->fx_1h` score `0.0142` n `33` status `ready` deltaP `5.8565` edge `0.0019` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
