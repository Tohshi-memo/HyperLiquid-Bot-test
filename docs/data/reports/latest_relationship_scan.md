# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T20:52:42.391176+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.5238` n `53` status `ready` deltaP `58.3203` edge `7.4796` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.4126` n `53` status `ready` deltaP `46.2493` edge `5.7732` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.0842` n `53` status `ready` deltaP `40.6938` edge `1.1696` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.567` n `53` status `ready` deltaP `33.6085` edge `1.1364` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3215` n `53` status `ready` deltaP `30.5223` edge `0.8196` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5165` n `53` status `ready` deltaP `40.1467` edge `0.4091` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.7463` n `53` status `ready` deltaP `48.3556` edge `0.1707` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.9809` n `53` status `ready` deltaP `40.6479` edge `0.065` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.8994` n `53` status `ready` deltaP `41.4606` edge `0.0728` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9444` n `53` status `ready` deltaP `36.4301` edge `0.0208` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8819` n `53` status `ready` deltaP `11.3942` edge `0.2926` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5217` n `53` status `ready` deltaP `5.8242` edge `0.1843` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3905` n `53` status `ready` deltaP `21.2609` edge `0.0091` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3256` n `53` status `ready` deltaP `17.7127` edge `0.0193` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.2761` n `53` status `ready` deltaP `5.7265` edge `0.1269` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1277` n `53` status `ready` deltaP `4.926` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1856` n `53` status `ready` deltaP `2.1721` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3599` n `53` status `ready` deltaP `-0.4039` edge `0.0304` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6392` n `53` status `ready` deltaP `-5.0164` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3264` n `53` status `ready` deltaP `-5.667` edge `0.0069` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
