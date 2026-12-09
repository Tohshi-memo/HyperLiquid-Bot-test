# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T05:52:28.249806+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6135`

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

- `news_risk_high->crypto_major_24h` score `96.4286` n `50` status `ready` deltaP `60.2292` edge `7.7928` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.574` n `50` status `ready` deltaP `48.0` edge `6.0068` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `17.0793` n `50` status `ready` deltaP `40.5278` edge `1.1703` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.259` n `50` status `ready` deltaP `36.0793` edge `1.1734` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8585` n `50` status `ready` deltaP `32.1341` edge `0.8536` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.6222` n `50` status `ready` deltaP `41.7917` edge `0.4055` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.5379` n `50` status `ready` deltaP `46.8611` edge `0.1633` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.8115` n `50` status `ready` deltaP `46.7847` edge `0.0933` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1332` n `50` status `ready` deltaP `44.5183` edge `0.0719` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1904` n `50` status `ready` deltaP `12.9401` edge `0.308` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.698` n `50` status `ready` deltaP `33.6951` edge `0.0185` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7748` n `50` status `ready` deltaP `7.1437` edge `0.1966` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5967` n `50` status `ready` deltaP `7.8293` edge `0.1396` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3036` n `50` status `ready` deltaP `20.9695` edge `0.0038` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2468` n `50` status `ready` deltaP `16.982` edge `0.0176` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2297` n `50` status `ready` deltaP `6.0958` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0311` n `50` status `ready` deltaP `2.8024` edge `0.0416` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.334` n `50` status `ready` deltaP `0.4072` edge `0.0007` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6026` n `50` status `ready` deltaP `-4.4491` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.051` n `50` status `ready` deltaP `-3.4085` edge `-0.0048` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
