# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T15:52:33.024779+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8240`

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

- `market_context_high->unknown_4h` score `275.1936` n `116` status `ready` deltaP `0.7149` edge `22.9347` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5802` n `116` status `ready` deltaP `29.7594` edge `0.1923` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3227` n `116` status `ready` deltaP `10.2313` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0926` n `116` status `ready` deltaP `8.9886` edge `-0.0008` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2722` n `116` status `ready` deltaP `16.966` edge `0.0317` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6591` n `116` status `ready` deltaP `-3.2934` edge `-0.0064` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7459` n `116` status `ready` deltaP `-5.5389` edge `-0.0075` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.7672` n `116` status `ready` deltaP `-0.2754` edge `-0.0094` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-0.8684` n `116` status `ready` deltaP `8.9834` edge `0.3059` maxDD `-24.836`
- `market_context_high->metal_1h` score `-1.1034` n `116` status `ready` deltaP `-8.3161` edge `-0.0233` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.5733` n `116` status `ready` deltaP `-4.522` edge `-0.0785` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.581` n `116` status `ready` deltaP `-12.5263` edge `0.0154` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6544` n `116` status `ready` deltaP `-4.6459` edge `0.0177` maxDD `-13.2394`
- `market_context_high->equity_24h` score `-2.1513` n `116` status `ready` deltaP `3.7177` edge `-0.1844` maxDD `-0.2397`
- `market_context_high->index_4h` score `-2.1715` n `116` status `ready` deltaP `-14.324` edge `-0.0081` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7014` n `116` status `ready` deltaP `-5.0935` edge `-0.1087` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9164` n `116` status `ready` deltaP `-9.7822` edge `-0.0532` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1046` n `116` status `ready` deltaP `-15.6329` edge `-0.0613` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.504` n `116` status `ready` deltaP `-0.0778` edge `-0.1916` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.7988` n `116` status `ready` deltaP `-3.8434` edge `0.1713` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
