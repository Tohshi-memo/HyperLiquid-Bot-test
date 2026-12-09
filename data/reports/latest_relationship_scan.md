# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T03:07:30.056414+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.4278` n `53` status `ready` deltaP `55.1953` edge `7.4091` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.7416` n `53` status `ready` deltaP `43.4715` edge `5.7358` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.8889` n `53` status `ready` deltaP `38.9577` edge `1.1649` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6665` n `53` status `ready` deltaP `34.5231` edge `1.1386` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4585` n `53` status `ready` deltaP `31.5894` edge `0.8239` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4041` n `53` status `ready` deltaP `39.6259` edge `0.4032` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4508` n `53` status `ready` deltaP `45.5778` edge `0.1646` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.9546` n `53` status `ready` deltaP `44.9882` edge `0.1172` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1703` n `53` status `ready` deltaP `44.052` edge `0.0781` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8867` n `53` status `ready` deltaP `11.3942` edge `0.293` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7471` n `53` status `ready` deltaP `34.1435` edge `0.0196` maxDD `-0.1304`
- `news_risk_high->metal_4h` score `1.5083` n `53` status `ready` deltaP `22.328` edge `0.0118` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.5073` n `53` status `ready` deltaP `5.8242` edge `0.1831` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.4346` n `53` status `ready` deltaP `18.9103` edge `0.0204` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9735` n `53` status `ready` deltaP `4.6595` edge `0.1088` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1253` n `53` status `ready` deltaP `4.926` edge `0.0045` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2922` n `53` status `ready` deltaP `0.9745` edge `0.0004` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3851` n `53` status `ready` deltaP `-0.1045` edge `0.0263` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6469` n `53` status `ready` deltaP `-5.1661` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.6309` n `53` status `ready` deltaP `-10.0073` edge `-0.0032` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
