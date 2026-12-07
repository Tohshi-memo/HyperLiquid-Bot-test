# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T21:07:27.688833+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6019`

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

- `news_risk_high->crypto_major_24h` score `90.4457` n `53` status `ready` deltaP `57.8497` edge `7.3929` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.1071` n `53` status `ready` deltaP `58.2911` edge `6.0008` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.8964` n `53` status `ready` deltaP `45.4661` edge `1.5388` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.1723` n `53` status `ready` deltaP `33.3707` edge `1.1051` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3541` n `53` status `ready` deltaP `31.6648` edge `0.8147` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4673` n `53` status `ready` deltaP `46.6989` edge `0.1585` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.4688` n `53` status `ready` deltaP `26.33` edge `0.1639` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.392` n `53` status `ready` deltaP `39.2436` edge `0.0453` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.949` n `53` status `ready` deltaP `36.3517` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.8309` n `53` status `ready` deltaP `34.1617` edge `0.0124` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.775` n `53` status `ready` deltaP `11.993` edge `0.2797` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.8924` n `53` status `ready` deltaP `4.5806` edge `0.1859` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3538` n `53` status `ready` deltaP `5.2254` edge `0.1743` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2372` n `53` status `ready` deltaP `19.8243` edge `0.0059` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0381` n `53` status `ready` deltaP `15.0181` edge `0.0133` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1421` n `53` status `ready` deltaP `5.0757` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.1979` n `53` status `ready` deltaP `-0.2542` edge `0.0429` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2874` n `53` status `ready` deltaP `1.1242` edge `-0.0002` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6594` n `53` status `ready` deltaP `-5.3158` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2006` n `53` status `ready` deltaP `-4.5519` edge `0.0156` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
