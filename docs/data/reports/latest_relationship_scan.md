# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T16:37:29.055440+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8308`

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

- `market_context_high->equity_24h` score `5.346` n `80` status `ready` deltaP `16.9444` edge `0.3522` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.232` n `80` status `ready` deltaP `26.9097` edge `0.0066` maxDD `0.0`
- `market_context_high->index_24h` score `1.1509` n `80` status `ready` deltaP `14.3403` edge `0.053` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2488` n `92` status `ready` deltaP `8.4678` edge `-0.0005` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.4116` n `80` status `ready` deltaP `6.3194` edge `-0.0063` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4712` n `92` status `ready` deltaP `-2.6946` edge `0.0038` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5317` n `92` status `ready` deltaP `-0.9763` edge `-0.0034` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6199` n `92` status `ready` deltaP `-3.8206` edge `-0.0028` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6393` n `92` status `ready` deltaP `-2.0612` edge `0.0054` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0242` n `92` status `ready` deltaP `-1.299` edge `-0.0099` maxDD `-1.3434`
- `market_context_high->equity_4h` score `-1.1633` n `92` status `ready` deltaP `-3.5658` edge `0.0783` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.2272` n `80` status `ready` deltaP `1.6667` edge `-0.0637` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6373` n `92` status `ready` deltaP `-15.6747` edge `0.0291` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.7953` n `92` status `ready` deltaP `-4.0419` edge `-0.0296` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.8098` n `92` status `ready` deltaP `-9.7229` edge `0.0076` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.1785` n `92` status `ready` deltaP `-8.8454` edge `-0.0215` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.4298` n `92` status `ready` deltaP `4.3213` edge `0.1368` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3899` n `92` status `ready` deltaP `-13.4991` edge `-0.1028` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.7747` n `92` status `ready` deltaP `-12.3807` edge `-0.2431` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.303` n `80` status `ready` deltaP `-19.9306` edge `-0.1707` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
