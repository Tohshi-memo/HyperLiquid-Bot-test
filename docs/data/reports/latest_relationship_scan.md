# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T19:52:39.356824+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8080`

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

- `market_context_high->unknown_4h` score `310.0802` n `116` status `ready` deltaP `0.8674` edge `25.8409` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6501` n `116` status `ready` deltaP `30.4538` edge `0.1935` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4145` n `116` status `ready` deltaP `11.878` edge `0.0023` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0184` n `116` status `ready` deltaP `10.0557` edge `0.0016` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2267` n `116` status `ready` deltaP `17.6605` edge `0.0329` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.4186` n `116` status `ready` deltaP `10.5078` edge `0.3534` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.5469` n `116` status `ready` deltaP `1.1135` edge `-0.0003` maxDD `-0.2158`
- `market_context_high->equity_24h` score `-0.5846` n `116` status `ready` deltaP `6.3219` edge `-0.0712` maxDD `-0.2397`
- `market_context_high->commodity_1h` score `-0.6622` n `116` status `ready` deltaP `-3.4431` edge `-0.0058` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7023` n `116` status `ready` deltaP `-5.0898` edge `-0.0049` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0169` n `116` status `ready` deltaP `-7.5676` edge `-0.0172` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3814` n `116` status `ready` deltaP `-4.522` edge `-0.0539` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4698` n `116` status `ready` deltaP `-11.1544` edge `0.0205` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5132` n `116` status `ready` deltaP `-4.3465` edge `0.0338` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1396` n `116` status `ready` deltaP `-14.4764` edge `-0.003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3473` n `116` status `ready` deltaP `-5.0935` edge `-0.0633` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7129` n `116` status `ready` deltaP `-9.0337` edge `-0.0321` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8914` n `116` status `ready` deltaP `-15.0231` edge `-0.0476` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4788` n `116` status `ready` deltaP `-0.0778` edge `-0.1895` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.9001` n `116` status `ready` deltaP `-1.0656` edge `0.268` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
