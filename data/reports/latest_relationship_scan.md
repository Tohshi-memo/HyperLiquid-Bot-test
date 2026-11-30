# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T10:22:34.898150+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8758`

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

- `market_context_high->equity_24h` score `6.3073` n `78` status `ready` deltaP `18.296` edge `0.4233` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5231` n `78` status `ready` deltaP `29.5139` edge `0.0135` maxDD `0.0`
- `market_context_high->index_24h` score `1.2938` n `78` status `ready` deltaP `15.6918` edge `0.0559` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2683` n `92` status `ready` deltaP `8.7672` edge `0.0` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4423` n `92` status `ready` deltaP `-2.5449` edge `0.0065` maxDD `-0.366`
- `market_context_high->fx_24h` score `-0.4428` n `78` status `ready` deltaP `5.0615` edge `-0.0135` maxDD `-1.4945`
- `market_context_high->metal_1h` score `-0.5543` n `92` status `ready` deltaP `-0.8266` edge `-0.0073` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6324` n `92` status `ready` deltaP `-3.6709` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8744` n `92` status `ready` deltaP `-4.3478` edge `-0.0095` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9918` n `92` status `ready` deltaP `-1.299` edge `-0.0072` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1253` n `78` status `ready` deltaP `1.4957` edge `-0.0495` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.545` n `92` status `ready` deltaP `-15.3698` edge `0.0389` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.966` n `92` status `ready` deltaP `-10.9424` edge `-0.0043` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9676` n `92` status `ready` deltaP `-4.6329` edge `-0.0177` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-1.991` n `92` status `ready` deltaP `-3.5928` edge `-0.0489` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3111` n `92` status `ready` deltaP `-8.546` edge `-0.0405` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.9431` n `92` status `ready` deltaP `2.3396` edge `0.0842` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5651` n `92` status `ready` deltaP `-13.3494` edge `-0.1184` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1759` n `92` status `ready` deltaP `-13.6003` edge `-0.2864` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.6734` n `78` status `ready` deltaP `-19.4044` edge `-0.0935` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
