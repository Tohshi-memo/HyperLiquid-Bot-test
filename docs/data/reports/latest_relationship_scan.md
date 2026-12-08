# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T03:37:30.275315+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6177`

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

- `news_risk_high->crypto_major_24h` score `91.5292` n `53` status `ready` deltaP `60.6227` edge `7.4647` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.9418` n `53` status `ready` deltaP `57.4245` edge `5.9928` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.6265` n `53` status `ready` deltaP `46.8526` edge `1.5904` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2483` n `53` status `ready` deltaP `36.2` edge `1.1759` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.0062` n `53` status `ready` deltaP `32.9614` edge `0.8604` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0251` n `53` status `ready` deltaP `51.0317` edge `0.1761` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.0233` n `53` status `ready` deltaP `30.8361` edge `0.2634` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.8008` n `53` status `ready` deltaP `42.2228` edge `0.0595` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1121` n `53` status `ready` deltaP `12.7415` edge `0.3028` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `3.0888` n `53` status `ready` deltaP `35.7215` edge `0.0235` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.6356` n `53` status `ready` deltaP `6.2733` edge `0.1908` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1735` n `53` status `ready` deltaP `16.3654` edge `0.0156` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1462` n `53` status `ready` deltaP `18.8219` edge `0.005` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.6363` n `53` status `ready` deltaP `3.7448` edge `0.0868` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.178` n `53` status `ready` deltaP `5.5248` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.291` n `53` status `ready` deltaP `1.1242` edge `-0.0005` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.559` n `53` status `ready` deltaP `-0.853` edge `0.0168` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6586` n `53` status `ready` deltaP `-5.3158` edge `-0.0027` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0193` n `53` status `ready` deltaP `-1.6056` edge `0.0192` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
