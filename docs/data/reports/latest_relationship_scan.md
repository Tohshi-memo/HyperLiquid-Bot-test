# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T23:07:30.975865+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5916`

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

- `news_risk_high->crypto_major_24h` score `90.9604` n `53` status `ready` deltaP `59.0629` edge `7.4277` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2667` n `53` status `ready` deltaP `58.2911` edge `6.0141` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.4224` n `53` status `ready` deltaP `46.506` edge `1.5757` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.5202` n `53` status `ready` deltaP `34.2839` edge `1.128` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5465` n `53` status `ready` deltaP `31.9692` edge `0.8287` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6622` n `53` status `ready` deltaP `48.0854` edge `0.1655` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.9373` n `53` status `ready` deltaP `27.7165` edge `0.1937` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.4839` n `53` status `ready` deltaP `39.8524` edge `0.0489` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `2.9982` n `53` status `ready` deltaP `35.5482` edge `0.0171` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `2.9757` n `53` status `ready` deltaP `36.6561` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8974` n `53` status `ready` deltaP `12.1427` edge `0.2889` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5001` n `53` status `ready` deltaP `5.8242` edge `0.1825` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.392` n `53` status `ready` deltaP `4.5806` edge `0.1442` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.1087` n `53` status `ready` deltaP `18.7588` edge `0.0023` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0896` n `53` status `ready` deltaP `15.6169` edge `0.0136` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1924` n `53` status `ready` deltaP `5.6745` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3114` n `53` status `ready` deltaP `0.8248` edge `-0.0002` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4631` n `53` status `ready` deltaP `-0.2542` edge `0.0208` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6571` n `53` status `ready` deltaP `-5.3158` edge `-0.0025` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1152` n `53` status `ready` deltaP `-3.1654` edge `0.0173` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
