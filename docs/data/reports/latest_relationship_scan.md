# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T01:37:40.737725+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.6621` n `53` status `ready` deltaP `55.8897` edge `7.424` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.6826` n `53` status `ready` deltaP `43.1243` edge `5.7332` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.5603` n `53` status `ready` deltaP `38.0896` edge `1.1433` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.5277` n `53` status `ready` deltaP `33.9134` edge `1.1311` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3039` n `53` status `ready` deltaP `30.8272` edge `0.8161` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4769` n `53` status `ready` deltaP `40.1467` edge `0.4058` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4171` n `53` status `ready` deltaP `45.2306` edge `0.1641` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.6648` n `53` status `ready` deltaP `43.9465` edge `0.1` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.0755` n `53` status `ready` deltaP `43.1374` edge `0.0763` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8327` n `53` status `ready` deltaP `11.2445` edge `0.2895` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7849` n `53` status `ready` deltaP `34.6008` edge `0.0197` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.433` n `53` status `ready` deltaP `5.3751` edge `0.1799` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4029` n `53` status `ready` deltaP `21.5658` edge `0.0081` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3951` n `53` status `ready` deltaP `18.4612` edge `0.0201` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.0023` n `53` status `ready` deltaP `4.6595` edge `0.1112` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1121` n `53` status `ready` deltaP `4.7763` edge `0.0044` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.279` n `53` status `ready` deltaP `1.1242` edge `0.0005` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3119` n `53` status `ready` deltaP `0.1949` edge `0.0304` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6189` n `53` status `ready` deltaP `-4.717` edge `-0.0016` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.5549` n `53` status `ready` deltaP `-8.9656` edge `-0.0004` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
