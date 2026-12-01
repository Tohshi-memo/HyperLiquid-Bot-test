# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T23:52:47.312218+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7804`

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

- `market_context_high->unknown_4h` score `176.6828` n `116` status `ready` deltaP `0.41` edge `14.7275` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0204` n `114` status `ready` deltaP `29.5779` edge `0.2302` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3561` n `116` status `ready` deltaP `10.8301` edge `0.0018` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1616` n `116` status `ready` deltaP `7.6167` edge `-0.0005` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2635` n `114` status `ready` deltaP `17.5987` edge `0.0286` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5789` n `116` status `ready` deltaP `-1.7964` edge `-0.0061` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6524` n `116` status `ready` deltaP `-4.1916` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8751` n `116` status `ready` deltaP `-5.4718` edge `-0.013` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9731` n `116` status `ready` deltaP `9.5931` edge `0.2884` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2334` n `116` status `ready` deltaP `-2.7256` edge `-0.0469` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2798` n `114` status `ready` deltaP `-2.8874` edge `-0.0347` maxDD `-0.2158`
- `market_context_high->commodity_4h` score `-1.5417` n `116` status `ready` deltaP `-11.3068` edge `0.0123` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5849` n `116` status `ready` deltaP `-4.6459` edge `0.0266` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.0055` n `116` status `ready` deltaP `-11.7325` edge `-0.0041` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3556` n `116` status `ready` deltaP `-3.874` edge `-0.0725` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4072` n `116` status `ready` deltaP `-10.7548` edge `-0.0357` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8104` n `116` status `ready` deltaP `-9.0337` edge `-0.0446` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.9776` n `114` status `ready` deltaP `-7.3374` edge `-0.266` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.4146` n `114` status `ready` deltaP `-0.2832` edge `-0.513` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.964` n `116` status `ready` deltaP `-5.2249` edge `-0.0614` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
