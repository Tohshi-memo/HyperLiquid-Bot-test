# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T19:37:29.487322+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9100`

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

- `market_context_high->equity_24h` score `4.934` n `72` status `ready` deltaP `17.0139` edge `0.3174` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.8252` n `72` status `ready` deltaP `14.4097` edge `0.0254` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4752` n `72` status `ready` deltaP `13.8889` edge `0.0087` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2781` n `87` status `ready` deltaP `8.5192` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.156` n `87` status `ready` deltaP `6.7791` edge `0.0074` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0773` n `72` status `ready` deltaP `25.8681` edge `-0.0267` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.4073` n `87` status `ready` deltaP `-1.7723` edge `0.0067` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.426` n `87` status `ready` deltaP `0.425` edge `-0.0016` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.5439` n `72` status `ready` deltaP `6.0764` edge `-0.0055` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.6649` n `87` status `ready` deltaP `-4.2209` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6987` n `87` status `ready` deltaP `1.3492` edge `0.0064` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1414` n `87` status `ready` deltaP `-2.0665` edge `-0.0395` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1947` n `87` status `ready` deltaP `-14.4256` edge `-0.0104` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3935` n `87` status `ready` deltaP `-7.6691` edge `-0.0569` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4864` n `87` status `ready` deltaP `-24.1152` edge `-0.0002` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-4.0201` n `87` status `ready` deltaP `-9.0657` edge `-0.0709` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.3217` n `87` status `ready` deltaP `-2.828` edge `-0.0581` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.7214` n `87` status `ready` deltaP `-11.9726` edge `-0.1406` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.0538` n `87` status `ready` deltaP `-21.3589` edge `-0.3961` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-17.1744` n `72` status `ready` deltaP `-22.9167` edge `-0.2611` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
