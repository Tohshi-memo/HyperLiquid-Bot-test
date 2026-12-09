# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T14:22:38.775705+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9362`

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

- `news_risk_high->crypto_major_24h` score `90.4501` n `50` status `ready` deltaP `55.3681` edge `7.327` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.5196` n `50` status `ready` deltaP `48.0` edge `5.8356` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.5143` n `31` status `ready` deltaP `53.6585` edge `1.6018` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9845` n `50` status `ready` deltaP `46.2569` edge `1.3742` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.9357` n `50` status `ready` deltaP `31.6585` edge `1.0926` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.7419` n `50` status `ready` deltaP `31.9817` edge `0.8449` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `11.1647` n `31` status `ready` deltaP `32.6269` edge `0.7636` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.339` n `50` status `ready` deltaP `40.5764` edge `0.39` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0912` n `50` status `ready` deltaP `51.7222` edge `0.177` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8679` n `50` status `ready` deltaP `51.125` edge `0.1524` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2195` n `31` status `ready` deltaP `17.6598` edge `0.3459` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2266` n `50` status `ready` deltaP `45.2805` edge `0.0746` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7623` n `50` status `ready` deltaP `11.1437` edge `0.2843` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4036` n `50` status `ready` deltaP `30.4939` edge `0.0153` maxDD `-0.1304`
- `market_context_high->equity_4h` score `2.0123` n `31` status `ready` deltaP `16.3454` edge `0.1111` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.8967` n `31` status `ready` deltaP `23.9133` edge `0.0298` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.8271` n `50` status `ready` deltaP `7.8293` edge `0.1588` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.7712` n `50` status `ready` deltaP `7.5928` edge `0.1933` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6889` n `31` status `ready` deltaP `20.6382` edge `0.0214` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5282` n `50` status `ready` deltaP `22.0366` edge `0.0154` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
