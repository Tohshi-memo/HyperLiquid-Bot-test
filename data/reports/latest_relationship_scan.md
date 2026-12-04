# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T04:22:25.080860+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7328`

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

- `market_context_high->unknown_4h` score `211.3157` n `116` status `ready` deltaP `0.2576` edge `17.6146` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.9461` n `116` status `ready` deltaP `17.5108` edge `1.5347` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6571` n `116` status `ready` deltaP `37.7455` edge `0.2288` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.331` n `116` status `ready` deltaP `9.7941` edge `0.1486` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.4826` n `116` status `ready` deltaP `15.5383` edge `0.5636` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5391` n `116` status `ready` deltaP `14.1235` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1658` n `116` status `ready` deltaP `12.9521` edge `0.0059` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1609` n `116` status `ready` deltaP `22.1744` edge `0.0525` maxDD `-5.0429`
- `market_context_high->index_24h` score `0.1269` n `116` status `ready` deltaP `5.801` edge `0.0246` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3079` n `116` status `ready` deltaP `2.3952` edge `0.0007` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5995` n `116` status `ready` deltaP `-3.5928` edge `-0.0017` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7969` n `116` status `ready` deltaP `0.7433` edge `0.0917` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8581` n `116` status `ready` deltaP `-2.4653` edge `0.041` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.8728` n `116` status `ready` deltaP `-5.9209` edge `-0.0097` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0719` n `116` status `ready` deltaP `-3.1385` edge `-0.0237` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.628` n `116` status `ready` deltaP `-2.3496` edge `0.0101` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9613` n `116` status `ready` deltaP `-12.0374` edge `0.0036` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2164` n `116` status `ready` deltaP `-5.7403` edge `0.0096` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.5401` n `116` status `ready` deltaP `-14.2609` edge `-0.0234` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.3876` n `116` status `ready` deltaP `-0.0778` edge `-0.1819` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
