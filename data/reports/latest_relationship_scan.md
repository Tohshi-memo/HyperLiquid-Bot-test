# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T17:52:33.602688+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.9285` n `53` status `ready` deltaP `59.9294` edge `7.5026` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.0194` n `53` status `ready` deltaP `48.2391` edge `5.8105` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.324` n `53` status `ready` deltaP `42.3465` edge `1.2619` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1993` n `53` status `ready` deltaP `35.4378` edge `1.1769` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7361` n `53` status `ready` deltaP `31.8943` edge `0.845` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4512` n `53` status `ready` deltaP `39.6749` edge `0.4068` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8113` n `53` status `ready` deltaP `48.7786` edge `0.1733` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9408` n `53` status `ready` deltaP `41.9179` edge `0.0732` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.6264` n `53` status `ready` deltaP `38.8411` edge `0.0475` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0346` n `53` status `ready` deltaP `37.4972` edge `0.0212` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `3.0066` n `53` status `ready` deltaP `11.8433` edge `0.3` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.67` n `53` status `ready` deltaP `6.9461` edge `0.1516` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5829` n `53` status `ready` deltaP `5.9739` edge `0.1884` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4549` n `53` status `ready` deltaP `21.8707` edge `0.0104` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2897` n `53` status `ready` deltaP `17.2636` edge `0.0193` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1038` n `53` status `ready` deltaP `4.6266` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1976` n `53` status `ready` deltaP `2.0224` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.258` n `53` status `ready` deltaP `0.3446` edge `0.0339` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6213` n `53` status `ready` deltaP `-4.717` edge `-0.0019` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1938` n `53` status `ready` deltaP `-3.6853` edge `0.0107` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
