# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T20:07:27.717086+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9078`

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

- `market_context_high->equity_24h` score `4.32` n `71` status `ready` deltaP `16.7792` edge `0.2678` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.7536` n `71` status `ready` deltaP `14.175` edge `0.021` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.5494` n `71` status `ready` deltaP `14.3632` edge `0.0097` maxDD `-0.8012`
- `market_context_high->fx_1h` score `0.3144` n `86` status `ready` deltaP `9.1874` edge `0.0012` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.2792` n `71` status `ready` deltaP `26.7924` edge `-0.0109` maxDD `-8.5534`
- `market_context_high->fx_4h` score `0.1338` n `86` status `ready` deltaP `6.5762` edge `0.0069` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.4094` n `86` status `ready` deltaP `0.7137` edge `-0.0014` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.4309` n `86` status `ready` deltaP `-2.2107` edge `0.0066` maxDD `-0.4347`
- `market_context_high->metal_24h` score `-0.6094` n `71` status `ready` deltaP `5.6264` edge `-0.0109` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.6442` n `86` status `ready` deltaP `-3.8226` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7761` n `86` status `ready` deltaP `0.8012` edge `0.0036` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1754` n `86` status `ready` deltaP `-2.6145` edge `-0.0402` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.2434` n `86` status `ready` deltaP `-15.2864` edge `-0.0109` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.4275` n `86` status `ready` deltaP `-8.1743` edge `-0.0579` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4307` n `86` status `ready` deltaP `-24.1527` edge `0.0026` maxDD `-2.5903`
- `market_context_high->equity_4h` score `-4.1133` n `86` status `ready` deltaP `-9.7206` edge `-0.0743` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.4024` n `86` status `ready` deltaP `-3.5096` edge `-0.0639` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.7813` n `86` status `ready` deltaP `-12.4217` edge `-0.1426` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.2182` n `86` status `ready` deltaP `-22.2277` edge `-0.404` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-17.6597` n `71` status `ready` deltaP `-23.973` edge `-0.2945` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
