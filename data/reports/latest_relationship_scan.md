# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T03:37:36.353637+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7334`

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

- `market_context_high->unknown_4h` score `214.0289` n `116` status `ready` deltaP `0.2576` edge `17.8407` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.7846` n `116` status `ready` deltaP `17.5108` edge `1.514` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6751` n `116` status `ready` deltaP `37.7455` edge `0.2303` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.1429` n `116` status `ready` deltaP `9.2733` edge `0.1364` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.3917` n `116` status `ready` deltaP `15.0809` edge `0.555` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5391` n `116` status `ready` deltaP `14.1235` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1753` n `116` status `ready` deltaP `13.1045` edge `0.0061` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1648` n `116` status `ready` deltaP `22.1744` edge `0.053` maxDD `-5.0429`
- `market_context_high->index_24h` score `0.0612` n `116` status `ready` deltaP `5.2802` edge `0.0226` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3336` n `116` status `ready` deltaP `1.9461` edge `0.0004` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6283` n `116` status `ready` deltaP `-4.0419` edge `-0.0024` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8281` n `116` status `ready` deltaP `0.5936` edge `0.0887` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8794` n `116` status `ready` deltaP `-2.7702` edge `0.0403` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9` n `116` status `ready` deltaP `-6.37` edge `-0.0102` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1319` n `116` status `ready` deltaP `-3.5876` edge `-0.0284` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.7727` n `116` status `ready` deltaP `-2.807` edge `-0.0054` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9817` n `116` status `ready` deltaP `-12.1899` edge `0.002` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2281` n `116` status `ready` deltaP `-5.89` edge `0.0091` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6211` n `116` status `ready` deltaP `-14.7183` edge `-0.0271` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4617` n `116` status `ready` deltaP `-0.5987` edge `-0.1846` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
