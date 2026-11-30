# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T04:52:29.539088+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8944`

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

- `market_context_high->commodity_24h` score `3.2235` n `65` status `ready` deltaP `33.3333` edge `0.0464` maxDD `0.0`
- `market_context_high->equity_24h` score `1.794` n `65` status `ready` deltaP `15.2191` edge `0.0677` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1329` n `65` status `ready` deltaP `15.8307` edge `0.0106` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3804` n `65` status `ready` deltaP `12.6149` edge `0.0003` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2776` n `92` status `ready` deltaP `8.9169` edge `0.0002` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.3559` n `92` status `ready` deltaP `-1.3473` edge `0.0096` maxDD `-0.366`
- `market_context_high->fx_4h` score `-0.4917` n `88` status `ready` deltaP `1.2334` edge `-0.0014` maxDD `-0.8237`
- `market_context_high->index_1h` score `-0.6262` n `92` status `ready` deltaP `-3.5212` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6407` n `92` status `ready` deltaP `-2.1739` edge `-0.0094` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9467` n `65` status `ready` deltaP `3.5043` edge `-0.04` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.2342` n `88` status `ready` deltaP `-3.0349` edge `-0.009` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.6103` n `88` status `ready` deltaP `-16.505` edge `0.0381` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.0779` n `88` status `ready` deltaP `-12.7494` edge `-0.0066` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1576` n `92` status `ready` deltaP `-4.6407` edge `-0.0558` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.2443` n `88` status `ready` deltaP `-6.444` edge `-0.0411` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-2.4101` n `92` status `ready` deltaP `-9.4442` edge `-0.0472` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.5531` n `88` status `ready` deltaP `-1.2472` edge `0.0299` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6382` n `92` status `ready` deltaP `-13.6488` edge `-0.1225` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.6532` n `88` status `ready` deltaP `-17.1702` edge `-0.3238` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.6928` n `65` status `ready` deltaP `-31.1672` edge `-0.4993` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
