# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T14:07:30.066499+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8316`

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

- `market_context_high->equity_24h` score `6.7377` n `80` status `ready` deltaP `18.6806` edge `0.4566` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.2202` n `80` status `ready` deltaP `27.2569` edge `0.0033` maxDD `0.0`
- `market_context_high->index_24h` score `1.4037` n `80` status `ready` deltaP `16.0764` edge `0.0625` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2426` n `92` status `ready` deltaP `8.3181` edge `-0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4377` n `92` status `ready` deltaP `-2.3952` edge `0.0061` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5044` n `92` status `ready` deltaP `-0.5272` edge `-0.0029` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.5573` n `80` status `ready` deltaP `4.5833` edge `-0.0134` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.5942` n `92` status `ready` deltaP `-3.3715` edge `-0.0025` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6393` n `92` status `ready` deltaP `-2.0612` edge `0.0054` maxDD `-0.5561`
- `market_context_high->equity_4h` score `-0.9424` n `92` status `ready` deltaP `-2.3463` edge `0.0985` maxDD `-6.9605`
- `market_context_high->fx_4h` score `-1.0266` n `92` status `ready` deltaP `-1.299` edge `-0.0101` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1375` n `80` status `ready` deltaP `1.6667` edge `-0.0522` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6121` n `92` status `ready` deltaP `-15.3698` edge `0.0303` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.6442` n `92` status `ready` deltaP `-3.5928` edge `-0.02` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.7536` n `92` status `ready` deltaP `-8.8083` edge `0.0087` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.0624` n `92` status `ready` deltaP `-8.0969` edge `-0.0116` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.1926` n `92` status `ready` deltaP `4.3213` edge `0.1672` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.2891` n `92` status `ready` deltaP `-13.05` edge `-0.0974` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6226` n `92` status `ready` deltaP `-12.3807` edge `-0.2236` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.6314` n `80` status `ready` deltaP `-19.9306` edge `-0.0846` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
