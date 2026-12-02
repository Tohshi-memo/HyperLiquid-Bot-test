# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T13:37:30.697772+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8200`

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

- `market_context_high->unknown_4h` score `260.5356` n `116` status `ready` deltaP `0.7149` edge `21.7132` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5754` n `116` status `ready` deltaP `29.7594` edge `0.1919` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2728` n `116` status `ready` deltaP `9.3331` edge `0.0011` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1795` n `116` status `ready` deltaP `7.6167` edge `-0.0028` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2769` n `116` status `ready` deltaP `16.966` edge `0.0311` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6918` n `116` status `ready` deltaP `-3.7425` edge `-0.0076` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7163` n `116` status `ready` deltaP `-5.0898` edge `-0.0067` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8687` n `116` status `ready` deltaP `-0.449` edge `-0.0167` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.0442` n `116` status `ready` deltaP `-7.7173` edge `-0.0197` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.2872` n `116` status `ready` deltaP `8.0687` edge `0.2583` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.4463` n `116` status `ready` deltaP `-3.9232` edge `-0.0662` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.6826` n `116` status `ready` deltaP `-13.7458` edge `0.0105` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7409` n `116` status `ready` deltaP `-5.2447` edge `0.0106` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.2011` n `116` status `ready` deltaP `-14.324` edge `-0.0119` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.933` n `116` status `ready` deltaP `-5.0935` edge `-0.1384` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9476` n `116` status `ready` deltaP `-9.9319` edge `-0.0562` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1298` n `116` status `ready` deltaP `-15.6329` edge `-0.0634` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-3.1823` n `116` status `ready` deltaP `3.3705` edge `-0.268` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.6192` n `116` status `ready` deltaP `-0.0778` edge `-0.2012` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.2052` n `116` status `ready` deltaP `-7.3591` edge `-0.0781` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
