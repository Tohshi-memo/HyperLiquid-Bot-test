# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T04:52:26.320280+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7343`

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

- `market_context_high->unknown_4h` score `211.0277` n `116` status `ready` deltaP `0.2576` edge `17.5906` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.0428` n `116` status `ready` deltaP `17.5108` edge `1.5471` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6439` n `116` status `ready` deltaP `37.7455` edge `0.2277` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.4475` n `116` status `ready` deltaP `10.1413` edge `0.156` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.56` n `116` status `ready` deltaP `15.8431` edge `0.5715` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5547` n `116` status `ready` deltaP `14.4229` edge `0.0033` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.1679` n `116` status `ready` deltaP `6.1483` edge `0.0257` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1585` n `116` status `ready` deltaP `22.1744` edge `0.0522` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1484` n `116` status `ready` deltaP `12.6472` edge `0.0057` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2892` n `116` status `ready` deltaP `2.6946` edge `0.0011` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5823` n `116` status `ready` deltaP `-3.2934` edge `-0.0015` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7525` n `116` status `ready` deltaP `1.0427` edge `0.0954` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.851` n `116` status `ready` deltaP `-5.6215` edge `-0.0089` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8566` n `116` status `ready` deltaP `-2.4653` edge `0.0412` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.036` n `116` status `ready` deltaP `-2.8391` edge `-0.0211` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.5194` n `116` status `ready` deltaP `-2.0448` edge `0.022` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9448` n `116` status `ready` deltaP `-11.885` edge `0.0047` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1883` n `116` status `ready` deltaP `-5.4409` edge `0.0112` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.4809` n `116` status `ready` deltaP `-13.9561` edge `-0.0205` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.337` n `116` status `ready` deltaP `0.2694` edge `-0.18` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
