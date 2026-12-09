# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T05:07:27.240985+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6109`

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

- `news_risk_high->crypto_major_24h` score `96.5918` n `50` status `ready` deltaP `60.2292` edge `7.8064` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.5632` n `50` status `ready` deltaP `48.0` edge `6.0059` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `16.7497` n `50` status `ready` deltaP `40.0069` edge `1.1463` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.264` n `50` status `ready` deltaP `36.2317` edge `1.1728` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.7763` n `50` status `ready` deltaP `31.6768` edge `0.8498` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.6843` n `50` status `ready` deltaP `42.3125` edge `0.4072` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4734` n `50` status `ready` deltaP `46.3403` edge `0.1614` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.6978` n `50` status `ready` deltaP `46.2639` edge `0.0873` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1016` n `50` status `ready` deltaP `44.2134` edge `0.0713` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.2119` n `50` status `ready` deltaP `13.0898` edge `0.3088` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.6932` n `50` status `ready` deltaP `33.6951` edge `0.0181` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7736` n `50` status `ready` deltaP `7.1437` edge `0.1965` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5715` n `50` status `ready` deltaP `7.8293` edge `0.1375` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.306` n `50` status `ready` deltaP `20.9695` edge `0.004` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2456` n `50` status `ready` deltaP `16.982` edge `0.0175` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2034` n `50` status `ready` deltaP `5.7964` edge `0.0052` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0514` n `50` status `ready` deltaP `2.9521` edge `0.0423` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3508` n `50` status `ready` deltaP `0.2575` edge `0.0003` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6019` n `50` status `ready` deltaP `-4.4491` edge `-0.0012` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0604` n `50` status `ready` deltaP `-3.561` edge `-0.005` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
