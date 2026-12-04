# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T09:52:29.305699+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6819`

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

- `market_context_high->unknown_4h` score `257.5561` n `116` status `ready` deltaP `0.8674` edge `21.4639` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1247` n `116` status `ready` deltaP `17.5108` edge `1.5576` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5311` n `116` status `ready` deltaP `37.7455` edge `0.2183` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2363` n `116` status `ready` deltaP `10.8358` edge `0.2171` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `2.0309` n `116` status `ready` deltaP `17.3675` edge `0.6217` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4955` n `116` status `ready` deltaP `13.375` edge `0.0027` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.4864` n `116` status `ready` deltaP `8.4052` edge `0.0372` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.121` n `116` status `ready` deltaP `21.8272` edge `0.0497` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0519` n `116` status `ready` deltaP `11.1228` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2861` n `116` status `ready` deltaP `2.6946` edge `0.0015` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5948` n `116` status `ready` deltaP `-3.5928` edge `-0.0011` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.5966` n `116` status `ready` deltaP `2.2403` edge `0.1074` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7707` n `116` status `ready` deltaP `-4.5736` edge `-0.0056` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8761` n `116` status `ready` deltaP `-2.4653` edge `0.0387` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9705` n `116` status `ready` deltaP `-2.6894` edge `-0.0137` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0233` n `116` status `ready` deltaP `-1.1301` edge `0.0795` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8695` n `116` status `ready` deltaP `-11.4277` edge `0.0113` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1057` n `116` status `ready` deltaP `-4.8421` edge `0.0178` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.1971` n `116` status `ready` deltaP `-12.5841` edge `-0.006` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1125` n `116` status `ready` deltaP `0.6166` edge `-0.1636` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
