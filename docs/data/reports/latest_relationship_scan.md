# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T22:37:26.241468+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8714`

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

- `market_context_high->commodity_24h` score `2.7228` n `67` status `ready` deltaP `31.7371` edge `0.0539` maxDD `-2.4199`
- `market_context_high->equity_24h` score `1.7577` n `67` status `ready` deltaP `15.7702` edge `0.061` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.7245` n `67` status `ready` deltaP `16.1588` edge `0.0118` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4377` n `67` status `ready` deltaP `13.166` edge `0.0014` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3296` n `82` status `ready` deltaP `9.5845` edge `0.0005` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0215` n `82` status `ready` deltaP `5.4878` edge `0.0048` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3614` n `82` status `ready` deltaP `-1.0479` edge `0.0069` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.3659` n `82` status `ready` deltaP `1.2195` edge `0.0008` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6831` n `82` status `ready` deltaP `-4.5567` edge `-0.006` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8403` n `67` status `ready` deltaP `4.5605` edge `-0.0334` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9816` n `82` status `ready` deltaP `-0.7622` edge `-0.0031` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2582` n `82` status `ready` deltaP `-4.3413` edge `-0.0393` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1783` n `82` status `ready` deltaP `-23.933` edge `0.0148` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3533` n `82` status `ready` deltaP `-16.9207` edge `-0.0141` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8703` n `82` status `ready` deltaP `-11.4329` edge `-0.0881` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.956` n `82` status `ready` deltaP `-10.0555` edge `-0.0638` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.5696` n `82` status `ready` deltaP `-5.9451` edge `-0.0691` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-6.0283` n `82` status `ready` deltaP `-14.8496` edge `-0.147` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.4368` n `82` status `ready` deltaP `-23.4756` edge `-0.4139` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.4347` n `67` status `ready` deltaP `-28.3401` edge `-0.4133` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
