# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T22:37:32.663019+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5961`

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

- `news_risk_high->crypto_major_24h` score `91.2419` n `53` status `ready` deltaP `57.4522` edge `7.4619` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.1318` n `53` status `ready` deltaP `45.034` edge `5.7579` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.7794` n `53` status `ready` deltaP `39.4785` edge `1.1523` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3478` n `53` status `ready` deltaP `32.9987` edge `1.1222` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1443` n `53` status `ready` deltaP `29.9126` edge `0.8089` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5033` n `53` status `ready` deltaP `40.1467` edge `0.408` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.6214` n `53` status `ready` deltaP `47.1403` edge `0.1684` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.227` n `53` status `ready` deltaP `41.8632` edge `0.0774` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.9042` n `53` status `ready` deltaP `41.4606` edge `0.0732` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8921` n `53` status `ready` deltaP `35.8203` edge `0.0205` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8279` n `53` status `ready` deltaP `11.2445` edge `0.2891` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4785` n `53` status `ready` deltaP `5.8242` edge `0.1807` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3239` n `53` status `ready` deltaP `20.8036` edge `0.0066` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2873` n `53` status `ready` deltaP `17.2636` edge `0.0191` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.1177` n `53` status `ready` deltaP `4.8119` edge `0.1198` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1768` n `53` status `ready` deltaP `5.5248` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2215` n `53` status `ready` deltaP `1.723` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.427` n `53` status `ready` deltaP `-0.5536` edge `0.0258` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6485` n `53` status `ready` deltaP `-5.1661` edge `-0.0024` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.4076` n `53` status `ready` deltaP `-6.8823` edge `0.0046` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
