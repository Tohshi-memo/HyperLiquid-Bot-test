# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T05:52:26.868568+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7338`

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

- `market_context_high->unknown_4h` score `204.6545` n `116` status `ready` deltaP `0.2576` edge `17.0595` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1481` n `116` status `ready` deltaP `17.5108` edge `1.5606` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6127` n `116` status `ready` deltaP `37.7455` edge `0.2251` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.6565` n `116` status `ready` deltaP `10.4885` edge `0.1711` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.7141` n `116` status `ready` deltaP `16.3004` edge `0.5882` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5547` n `116` status `ready` deltaP `14.4229` edge `0.0033` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.2396` n `116` status `ready` deltaP `6.6691` edge `0.0282` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1546` n `116` status `ready` deltaP `22.1744` edge `0.0517` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1207` n `116` status `ready` deltaP `12.1899` edge `0.0052` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2705` n `116` status `ready` deltaP `2.994` edge `0.0015` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5706` n `116` status `ready` deltaP `-3.1437` edge `-0.001` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6987` n `116` status `ready` deltaP `1.4918` edge `0.0993` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8027` n `116` status `ready` deltaP `-5.0227` edge `-0.0067` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8534` n `116` status `ready` deltaP `-2.4653` edge `0.0416` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9417` n `116` status `ready` deltaP `-2.2403` edge `-0.013` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.2552` n `116` status `ready` deltaP `-1.435` edge `0.0518` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8976` n `116` status `ready` deltaP `-11.4277` edge `0.0077` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1455` n `116` status `ready` deltaP `-4.9918` edge `0.0137` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.3445` n `116` status `ready` deltaP `-13.3463` edge `-0.0132` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.2661` n `116` status `ready` deltaP `0.6166` edge `-0.1764` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
