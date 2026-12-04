# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T18:37:25.910992+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6771`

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

- `market_context_high->unknown_4h` score `301.8875` n `116` status `ready` deltaP `1.6296` edge `25.1531` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.8407` n `116` status `ready` deltaP `37.7455` edge `0.2441` maxDD `-3.3879`
- `market_context_high->equity_24h` score `4.6621` n `116` status `ready` deltaP `12.3983` edge `0.3255` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `4.6554` n `116` status `ready` deltaP `15.7747` edge `1.509` maxDD `-63.3858`
- `market_context_high->crypto_major_4h` score `1.8807` n `116` status `ready` deltaP `16.9102` edge `0.6055` maxDD `-24.836`
- `market_context_high->index_24h` score `1.0841` n `116` status `ready` deltaP `13.2663` edge `0.0546` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4285` n `116` status `ready` deltaP `12.1774` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0469` n `116` status `ready` deltaP `19.0494` edge `0.0467` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1325` n `116` status `ready` deltaP `7.9216` edge `0.0012` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3554` n `116` status `ready` deltaP `1.6467` edge `-0.0004` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6018` n `116` status `ready` deltaP `-3.7425` edge `-0.001` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6263` n `116` status `ready` deltaP `2.0906` edge `0.1046` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8089` n `116` status `ready` deltaP `-1.3983` edge `0.0402` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9725` n `116` status `ready` deltaP `-7.1185` edge `-0.0145` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0072` n `116` status `ready` deltaP `-2.8391` edge `-0.0174` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0889` n `116` status `ready` deltaP `-1.2826` edge `0.0721` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8759` n `116` status `ready` deltaP `-11.5801` edge `0.0115` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0193` n `116` status `ready` deltaP `-3.7942` edge `0.0219` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8118` n `116` status `ready` deltaP `-15.6329` edge `-0.0369` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.5988` n `116` status `ready` deltaP `3.0472` edge `-0.137` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
