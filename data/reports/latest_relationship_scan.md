# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T13:37:30.515963+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9314`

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

- `news_risk_high->crypto_major_24h` score `91.1674` n `50` status `ready` deltaP `55.8889` edge `7.3833` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.7608` n `50` status `ready` deltaP `48.0` edge `5.8557` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.6841` n `31` status `ready` deltaP `54.1159` edge `1.6129` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9027` n `50` status `ready` deltaP `45.9097` edge `1.3697` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.1055` n `50` status `ready` deltaP `32.1159` edge `1.1037` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.848` n `50` status `ready` deltaP `32.439` edge `0.8507` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `11.2709` n `31` status `ready` deltaP `33.0842` edge `0.7694` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3654` n `50` status `ready` deltaP `40.5764` edge `0.3922` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0912` n `50` status `ready` deltaP `51.7222` edge `0.177` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8427` n `50` status `ready` deltaP `51.125` edge `0.1503` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2399` n `31` status `ready` deltaP `17.8095` edge `0.3466` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2812` n `50` status `ready` deltaP `45.7378` edge `0.0761` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7826` n `50` status `ready` deltaP `11.2934` edge `0.285` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4485` n `50` status `ready` deltaP `30.9512` edge `0.016` maxDD `-0.1304`
- `market_context_high->equity_4h` score `2.0171` n `31` status `ready` deltaP `16.3454` edge `0.1115` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.9417` n `31` status `ready` deltaP `24.3706` edge `0.0305` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.8319` n `50` status `ready` deltaP `7.8293` edge `0.1592` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.7759` n `50` status `ready` deltaP `7.7425` edge `0.1927` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6913` n `31` status `ready` deltaP `20.6382` edge `0.0216` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5573` n `50` status `ready` deltaP `22.3415` edge `0.0158` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
