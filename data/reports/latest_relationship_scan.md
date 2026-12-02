# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T16:07:37.259160+00:00`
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

- `market_context_high->unknown_4h` score `275.5454` n `116` status `ready` deltaP `0.8674` edge `22.963` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6001` n `116` status `ready` deltaP `29.933` edge `0.1928` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3312` n `116` status `ready` deltaP `10.381` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0823` n `116` status `ready` deltaP `9.1411` edge `-0.0005` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2616` n `116` status `ready` deltaP `17.1397` edge `0.0319` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6583` n `116` status `ready` deltaP `-3.2934` edge `-0.0063` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.7401` n `116` status `ready` deltaP `-0.1017` edge `-0.0083` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.7467` n `116` status `ready` deltaP `-5.5389` edge `-0.0076` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.8175` n `116` status `ready` deltaP `9.1358` edge `0.3114` maxDD `-24.836`
- `market_context_high->metal_1h` score `-1.1026` n `116` status `ready` deltaP `-8.3161` edge `-0.0232` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.5778` n `116` status `ready` deltaP `-12.5263` edge `0.0158` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.578` n `116` status `ready` deltaP `-4.522` edge `-0.0791` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6668` n `116` status `ready` deltaP `-4.7956` edge `0.0171` maxDD `-13.2394`
- `market_context_high->equity_24h` score `-2.0007` n `116` status `ready` deltaP `3.8913` edge `-0.173` maxDD `-0.2397`
- `market_context_high->index_4h` score `-2.1668` n `116` status `ready` deltaP `-14.324` edge `-0.0075` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.6577` n `116` status `ready` deltaP `-5.0935` edge `-0.1031` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9125` n `116` status `ready` deltaP `-9.7822` edge `-0.0527` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0926` n `116` status `ready` deltaP `-15.6329` edge `-0.0603` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4908` n `116` status `ready` deltaP `-0.0778` edge `-0.1905` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.7219` n `116` status `ready` deltaP `-3.6698` edge `0.18` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
