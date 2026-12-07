# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T21:37:27.628854+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5992`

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

- `news_risk_high->crypto_major_24h` score `90.6391` n `53` status `ready` deltaP `58.1963` edge `7.4067` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.1863` n `53` status `ready` deltaP `58.2911` edge `6.0074` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.0729` n `53` status `ready` deltaP `45.8127` edge `1.5512` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2361` n `53` status `ready` deltaP `33.5229` edge `1.1094` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3589` n `53` status `ready` deltaP `31.6648` edge `0.8151` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5178` n `53` status `ready` deltaP `47.0455` edge `0.1604` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.5853` n `53` status `ready` deltaP `26.6767` edge `0.1713` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.415` n `53` status `ready` deltaP `39.3958` edge `0.0462` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.949` n `53` status `ready` deltaP `36.3517` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.8742` n `53` status `ready` deltaP `34.5083` edge `0.0137` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.817` n `53` status `ready` deltaP `12.1427` edge `0.2822` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.7676` n `53` status `ready` deltaP `4.5806` edge `0.1755` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3634` n `53` status `ready` deltaP `5.2254` edge `0.1751` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.202` n `53` status `ready` deltaP `19.5198` edge `0.005` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0488` n `53` status `ready` deltaP `15.1678` edge `0.0132` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1553` n `53` status `ready` deltaP `5.2254` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3126` n `53` status `ready` deltaP `0.8248` edge `-0.0003` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3335` n `53` status `ready` deltaP `-0.2542` edge `0.0316` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6672` n `53` status `ready` deltaP `-5.4655` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1787` n `53` status `ready` deltaP `-4.2053` edge `0.0161` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
