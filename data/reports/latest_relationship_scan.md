# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T02:07:34.990131+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.548` n `53` status `ready` deltaP `55.5425` edge `7.4168` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.6646` n `53` status `ready` deltaP `43.1243` edge `5.7317` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.6078` n `53` status `ready` deltaP `38.2632` edge `1.1461` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.5385` n `53` status `ready` deltaP `33.9134` edge `1.132` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3511` n `53` status `ready` deltaP `31.1321` edge `0.818` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4685` n `53` status `ready` deltaP `40.1467` edge `0.4051` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.3996` n `53` status `ready` deltaP `45.057` edge `0.1638` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.755` n `53` status `ready` deltaP `44.2938` edge `0.1052` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1059` n `53` status `ready` deltaP `43.4423` edge `0.0768` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8291` n `53` status `ready` deltaP `11.2445` edge `0.2892` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7593` n `53` status `ready` deltaP `34.2959` edge `0.0196` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.4665` n `53` status `ready` deltaP `5.6745` edge `0.1807` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4417` n `53` status `ready` deltaP `21.8707` edge `0.0093` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.4071` n `53` status `ready` deltaP `18.6109` edge `0.0201` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9687` n `53` status `ready` deltaP `4.6595` edge `0.1084` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1133` n `53` status `ready` deltaP `4.7763` edge `0.0045` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.279` n `53` status `ready` deltaP `1.1242` edge `0.0005` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3587` n `53` status `ready` deltaP `0.0452` edge `0.0275` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6368` n `53` status `ready` deltaP `-5.0164` edge `-0.0019` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.58` n `53` status `ready` deltaP `-9.3128` edge `-0.0013` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
