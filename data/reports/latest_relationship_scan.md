# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T10:52:34.759299+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8792`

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

- `market_context_high->unknown_4h` score `221.9136` n `116` status `ready` deltaP `0.7149` edge `18.4947` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.7158` n `116` status `ready` deltaP `29.7594` edge `0.2036` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2557` n `116` status `ready` deltaP `9.0337` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1851` n `116` status `ready` deltaP `7.4642` edge `-0.0025` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2839` n `116` status `ready` deltaP `16.966` edge `0.0302` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6532` n `116` status `ready` deltaP `-4.0419` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7471` n `116` status `ready` deltaP `-4.491` edge `-0.0097` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9655` n `116` status `ready` deltaP `-6.6694` edge `-0.0166` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.0885` n `116` status `ready` deltaP `-2.0115` edge `-0.0246` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.3083` n `116` status `ready` deltaP `-2.8753` edge `-0.0555` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-1.3133` n `116` status `ready` deltaP `7.6114` edge `0.258` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-1.6489` n `116` status `ready` deltaP `-4.6459` edge `0.0184` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7304` n `116` status `ready` deltaP `-14.0507` edge `0.0064` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1222` n `116` status `ready` deltaP `-13.2569` edge `-0.0089` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.6169` n `116` status `ready` deltaP `-3.874` edge `-0.106` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8026` n `116` status `ready` deltaP `-8.7343` edge `-0.0456` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8529` n `116` status `ready` deltaP `-13.9561` edge `-0.0515` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-4.4432` n `116` status `ready` deltaP `1.6344` edge `-0.3615` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.9302` n `116` status `ready` deltaP `-1.6403` edge `-0.2167` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.0537` n `116` status `ready` deltaP `-6.1396` edge `-0.0668` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
