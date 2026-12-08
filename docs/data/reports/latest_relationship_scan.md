# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T19:07:38.293505+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `91.7525` n `53` status `ready` deltaP `59.4095` edge `7.4914` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.722` n `53` status `ready` deltaP `47.3725` edge `5.7915` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.7855` n `53` status `ready` deltaP `41.48` edge `1.2228` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0195` n `53` status `ready` deltaP `34.6756` edge `1.167` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6421` n `53` status `ready` deltaP `31.5894` edge `0.8392` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4957` n `53` status `ready` deltaP `40.0216` edge `0.4082` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8005` n `53` status `ready` deltaP `48.7786` edge `0.1724` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9554` n `53` status `ready` deltaP `42.0703` edge `0.0734` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.7671` n `53` status `ready` deltaP `39.5343` edge `0.0546` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.02` n `53` status `ready` deltaP `37.3447` edge `0.021` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.931` n `53` status `ready` deltaP `11.8433` edge `0.2937` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.6098` n `53` status `ready` deltaP `6.7936` edge `0.1476` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5253` n `53` status `ready` deltaP `5.8242` edge `0.1846` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4877` n `53` status `ready` deltaP `22.1756` edge `0.0111` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3017` n `53` status `ready` deltaP `17.4133` edge `0.0193` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.182` n `53` status `ready` deltaP `2.1721` edge `0.0016` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2628` n `53` status `ready` deltaP `0.3446` edge `0.0335` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6298` n `53` status `ready` deltaP `-4.8667` edge `-0.002` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2505` n `53` status `ready` deltaP `-4.5519` edge `0.0092` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
