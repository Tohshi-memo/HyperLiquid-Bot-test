# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T22:07:28.792117+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5980`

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

- `news_risk_high->crypto_major_24h` score `90.8048` n `53` status `ready` deltaP `58.5429` edge `7.4182` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2475` n `53` status `ready` deltaP `58.2911` edge `6.0125` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.2279` n `53` status `ready` deltaP `46.1594` edge `1.5618` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2939` n `53` status `ready` deltaP `33.6751` edge `1.1132` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3757` n `53` status `ready` deltaP `31.6648` edge `0.8165` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5684` n `53` status `ready` deltaP `47.3921` edge `0.1623` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.7042` n `53` status `ready` deltaP `27.0233` edge `0.1789` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.4222` n `53` status `ready` deltaP `39.3958` edge `0.0468` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9502` n `53` status `ready` deltaP `36.3517` edge `0.0218` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.9163` n `53` status `ready` deltaP `34.855` edge `0.0149` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.841` n `53` status `ready` deltaP `12.1427` edge `0.2842` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.6188` n `53` status `ready` deltaP `4.5806` edge `0.1631` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3814` n `53` status `ready` deltaP `5.2254` edge `0.1766` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1633` n `53` status `ready` deltaP `19.2154` edge `0.0038` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0632` n `53` status `ready` deltaP `15.3175` edge `0.0134` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1673` n `53` status `ready` deltaP `5.3751` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3006` n `53` status `ready` deltaP `0.9745` edge `-0.0003` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4763` n `53` status `ready` deltaP `-0.2542` edge `0.0197` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6594` n `53` status `ready` deltaP `-5.3158` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1568` n `53` status `ready` deltaP `-3.8587` edge `0.0166` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
