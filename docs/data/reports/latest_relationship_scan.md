# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T02:52:39.253307+00:00`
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

- `market_context_high->unknown_4h` score `176.1768` n `116` status `ready` deltaP `0.7149` edge `14.6833` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.047` n `116` status `ready` deltaP `29.7594` edge `0.2312` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3717` n `116` status `ready` deltaP `11.1295` edge `0.0018` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1655` n `116` status `ready` deltaP `7.6167` edge `-0.001` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3136` n `116` status `ready` deltaP `16.6188` edge `0.0287` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6661` n `116` status `ready` deltaP `-3.1437` edge `-0.0083` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6727` n `116` status `ready` deltaP `-4.491` edge `-0.0051` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8339` n `116` status `ready` deltaP `-4.873` edge `-0.0117` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.8909` n `116` status `ready` deltaP `10.0504` edge `0.2959` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2747` n `116` status `ready` deltaP `-3.025` edge `-0.0502` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2767` n `116` status `ready` deltaP `-2.8795` edge `-0.0345` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.6122` n `116` status `ready` deltaP `-4.7956` edge `0.0241` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6395` n `116` status `ready` deltaP `-12.5263` edge `0.0079` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0973` n `116` status `ready` deltaP `-13.2569` edge `-0.0057` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3658` n `116` status `ready` deltaP `-10.2975` edge `-0.0353` maxDD `-2.1226`
- `market_context_high->equity_4h` score `-2.4203` n `116` status `ready` deltaP `-3.874` edge `-0.0808` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7948` n `116` status `ready` deltaP `-8.884` edge `-0.0436` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.8406` n `116` status `ready` deltaP `-6.675` edge `-0.259` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.2782` n `116` status `ready` deltaP `0.0719` edge `-0.504` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.6585` n `116` status `ready` deltaP `-3.7005` edge `-0.0324` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
