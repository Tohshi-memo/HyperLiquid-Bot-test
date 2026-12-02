# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T09:07:35.025196+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8746`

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

- `market_context_high->unknown_4h` score `206.2368` n `116` status `ready` deltaP `0.7149` edge `17.1883` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8514` n `116` status `ready` deltaP `29.7594` edge `0.2149` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2806` n `116` status `ready` deltaP `9.4828` edge `0.0011` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1709` n `116` status `ready` deltaP `7.6167` edge `-0.0017` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2999` n `116` status `ready` deltaP `16.7924` edge `0.0293` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6509` n `116` status `ready` deltaP `-4.0419` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7175` n `116` status `ready` deltaP `-4.0419` edge `-0.0089` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9383` n `116` status `ready` deltaP `-6.2203` edge `-0.0161` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1872` n `116` status `ready` deltaP `-2.7059` edge `-0.0282` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.2665` n `116` status `ready` deltaP `7.6114` edge `0.264` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.3363` n `116` status `ready` deltaP `-3.3244` edge `-0.0561` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.705` n `116` status `ready` deltaP `-5.095` edge `0.0142` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7328` n `116` status `ready` deltaP `-14.0507` edge `0.0061` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1026` n `116` status `ready` deltaP `-13.1045` edge `-0.0074` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.5459` n `116` status `ready` deltaP `-3.874` edge `-0.0969` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.7099` n `116` status `ready` deltaP `-12.889` edge `-0.0467` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7956` n `116` status `ready` deltaP `-8.5846` edge `-0.0457` maxDD `-16.7721`
- `market_context_high->equity_24h` score `-5.1133` n `116` status `ready` deltaP `0.5927` edge `-0.4104` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-5.1498` n `116` status `ready` deltaP `-2.8556` edge `-0.2269` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-6.9019` n `116` status `ready` deltaP `-5.5298` edge `-0.0514` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
