# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T01:37:30.766489+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5891`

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

- `news_risk_high->crypto_major_24h` score `91.1422` n `42` status `ready` deltaP `50.5208` edge `7.4998` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.7344` n `42` status `ready` deltaP `55.3571` edge `5.9893` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.9559` n `42` status `ready` deltaP `36.9048` edge `1.2675` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3281` n `53` status `ready` deltaP `35.4378` edge `1.1043` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4415` n `53` status `ready` deltaP `32.3516` edge `0.8174` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.4723` n `42` status `ready` deltaP `38.5665` edge `0.1298` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3531` n `53` status `ready` deltaP `39.3264` edge `0.0415` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.2916` n `42` status `ready` deltaP `35.0694` edge `0.0405` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.2653` n `53` status `ready` deltaP `39.6313` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7427` n `53` status `ready` deltaP `11.3942` edge `0.281` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.6611` n `42` status `ready` deltaP `17.6835` edge `0.0709` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.385` n `53` status `ready` deltaP `5.0757` edge `0.1779` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2971` n `53` status `ready` deltaP `20.4987` edge `0.0064` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8248` n `53` status `ready` deltaP `12.7726` edge `0.0105` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3397` n `53` status `ready` deltaP `7.3212` edge `0.0064` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `-0.0629` n `53` status `ready` deltaP `-1.5905` edge `0.0641` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.2072` n `53` status `ready` deltaP `2.0224` edge `0.0005` maxDD `-0.1665`
- `news_risk_high->fx_24h` score `-0.6048` n `42` status `ready` deltaP `-2.0338` edge `0.0211` maxDD `-0.8063`
- `news_risk_high->equity_1h` score `-0.6668` n `53` status `ready` deltaP `-2.0506` edge `0.0158` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7902` n `53` status `ready` deltaP `-7.5613` edge `-0.0046` maxDD `-0.7041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
