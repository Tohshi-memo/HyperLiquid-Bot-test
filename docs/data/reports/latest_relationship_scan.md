# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T02:37:26.915636+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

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

- `market_context_high->unknown_4h` score `388.7004` n `104` status `ready` deltaP `1.7354` edge `32.3868` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `12.6503` n `104` status `ready` deltaP `21.9418` edge `2.2165` maxDD `-45.2756`
- `market_context_high->equity_24h` score `10.3917` n `104` status `ready` deltaP `21.1538` edge `0.7446` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.9144` n `104` status `ready` deltaP `40.8921` edge `0.3126` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `5.689` n `104` status `ready` deltaP `22.3733` edge `0.9454` maxDD `-18.8824`
- `market_context_high->index_24h` score `3.2353` n `104` status `ready` deltaP `24.8264` edge `0.1041` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `0.6624` n `104` status `ready` deltaP `10.4127` edge `0.6115` maxDD `-36.3459`
- `market_context_high->fx_1h` score `0.4253` n `104` status `ready` deltaP `12.1603` edge `0.0018` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.0569` n `104` status `ready` deltaP `3.3394` edge `0.1665` maxDD `-11.8508`
- `market_context_high->equity_4h` score `-0.2263` n `104` status `ready` deltaP `1.8528` edge `0.1468` maxDD `-5.7203`
- `market_context_high->fx_24h` score `-0.2803` n `104` status `ready` deltaP `15.1442` edge `0.0428` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.3433` n `104` status `ready` deltaP `1.6697` edge `0.001` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.4678` n `104` status `ready` deltaP `4.8312` edge `-0.0002` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.6303` n `104` status `ready` deltaP `-4.468` edge `0.0001` maxDD `-0.423`
- `market_context_high->equity_1h` score `-0.9423` n `104` status `ready` deltaP `-3.017` edge `-0.0079` maxDD `-3.7569`
- `market_context_high->crypto_alt_1h` score `-1.0169` n `104` status `ready` deltaP `-1.4682` edge `0.1032` maxDD `-14.2357`
- `market_context_high->commodity_4h` score `-1.1886` n `104` status `ready` deltaP `-2.6853` edge `0.0451` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.4564` n `104` status `ready` deltaP `-8.9822` edge `0.0206` maxDD `-0.7945`
- `market_context_high->metal_1h` score `-1.6929` n `104` status `ready` deltaP `-9.4887` edge `-0.0153` maxDD `-1.0013`
- `market_context_high->metal_4h` score `-1.7557` n `104` status `ready` deltaP `-14.294` edge `-0.0366` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
