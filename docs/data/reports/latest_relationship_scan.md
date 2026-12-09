# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T00:22:27.671847+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.962` n `53` status `ready` deltaP `56.7578` edge `7.4432` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.8672` n `53` status `ready` deltaP `43.9924` edge `5.7428` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.6578` n `53` status `ready` deltaP `38.784` edge `1.1468` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3984` n `53` status `ready` deltaP `33.1512` edge `1.1254` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1697` n `53` status `ready` deltaP `30.065` edge `0.81` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4901` n `53` status `ready` deltaP `40.1467` edge `0.4069` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.5105` n `53` status `ready` deltaP `46.0986` edge `0.1661` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.479` n `53` status `ready` deltaP `43.0785` edge `0.0903` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.999` n `53` status `ready` deltaP `42.3752` edge `0.075` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8507` n `53` status `ready` deltaP `35.363` edge `0.0201` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8339` n `53` status `ready` deltaP `11.2445` edge `0.2896` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4365` n `53` status `ready` deltaP `5.5248` edge `0.1792` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3412` n `53` status `ready` deltaP `17.8624` edge `0.0196` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3241` n `53` status `ready` deltaP `20.9561` edge `0.0056` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0611` n `53` status `ready` deltaP `4.6595` edge `0.1161` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1385` n `53` status `ready` deltaP `5.0757` edge `0.0046` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2515` n `53` status `ready` deltaP `1.4236` edge `0.0008` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2688` n `53` status `ready` deltaP `0.4943` edge `0.032` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6026` n `53` status `ready` deltaP `-4.4176` edge `-0.0015` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.4911` n `53` status `ready` deltaP `-8.0975` edge `0.002` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
