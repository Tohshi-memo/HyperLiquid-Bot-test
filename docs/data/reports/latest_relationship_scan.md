# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T15:37:34.134151+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8312`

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

- `market_context_high->equity_24h` score `5.998` n `80` status `ready` deltaP `17.6389` edge `0.4019` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.1845` n `80` status `ready` deltaP `26.7361` edge `0.0038` maxDD `0.0`
- `market_context_high->index_24h` score `1.2604` n `80` status `ready` deltaP `15.0347` edge `0.0575` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.241` n `92` status `ready` deltaP `8.3181` edge `-0.0005` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.4734` n `80` status `ready` deltaP `5.625` edge `-0.0096` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4899` n `92` status `ready` deltaP `-2.8443` edge `0.0024` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5215` n `92` status `ready` deltaP `-0.8266` edge `-0.0031` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.5934` n `92` status `ready` deltaP `-3.3715` edge `-0.0024` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6354` n `92` status `ready` deltaP `-2.0612` edge `0.0059` maxDD `-0.5561`
- `market_context_high->equity_4h` score `-1.0279` n `92` status `ready` deltaP `-2.956` edge `0.0916` maxDD `-6.9605`
- `market_context_high->fx_4h` score `-1.029` n `92` status `ready` deltaP `-1.299` edge `-0.0103` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1796` n `80` status `ready` deltaP `1.6667` edge `-0.0576` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6404` n `92` status `ready` deltaP `-15.6747` edge `0.0287` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.697` n `92` status `ready` deltaP `-3.5928` edge `-0.0244` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.771` n `92` status `ready` deltaP `-9.1132` edge `0.0085` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.0826` n `92` status `ready` deltaP `-8.2466` edge `-0.0132` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.319` n `92` status `ready` deltaP `4.3213` edge `0.151` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.2891` n `92` status `ready` deltaP `-13.05` edge `-0.0974` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6905` n `92` status `ready` deltaP `-12.3807` edge `-0.2323` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.0448` n `80` status `ready` deltaP `-19.9306` edge `-0.1376` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
