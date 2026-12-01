# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T00:52:27.205821+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8078`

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

- `market_context_high->unknown_4h` score `21.0829` n `106` status `ready` deltaP `1.4669` edge `1.7538` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.6052` n `88` status `ready` deltaP `12.5789` edge `0.1529` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `1.4254` n `88` status `ready` deltaP `23.548` edge `0.0234` maxDD `-2.2619`
- `market_context_high->index_24h` score `0.6156` n `88` status `ready` deltaP `9.9747` edge `0.0375` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3347` n `114` status `ready` deltaP `10.5683` edge `0.0008` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.4577` n `106` status `ready` deltaP `2.6864` edge `-0.0056` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5415` n `114` status `ready` deltaP `-2.5239` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7155` n `114` status `ready` deltaP `-3.9159` edge `-0.0029` maxDD `-1.0176`
- `market_context_high->fx_24h` score `-0.7862` n `88` status `ready` deltaP `7.2759` edge `0.0` maxDD `-3.9436`
- `market_context_high->commodity_1h` score `-0.8187` n `114` status `ready` deltaP `-1.3473` edge `-0.0031` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.8643` n `114` status `ready` deltaP `-1.1319` edge `-0.0102` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.0879` n `106` status `ready` deltaP `-0.7047` edge `0.0689` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-1.0982` n `106` status `ready` deltaP `8.7178` edge `0.2782` maxDD `-24.836`
- `market_context_high->metal_4h` score `-1.5004` n `106` status `ready` deltaP `-5.4131` edge `-0.0056` maxDD `-1.3341`
- `market_context_high->crypto_major_1h` score `-1.5892` n `114` status `ready` deltaP `-5.5836` edge `0.0323` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5936` n `106` status `ready` deltaP `-13.9985` edge `0.0236` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.8296` n `106` status `ready` deltaP `-9.8338` edge `0.0058` maxDD `-0.984`
- `market_context_high->metal_24h` score `-2.5865` n `88` status `ready` deltaP `-4.356` edge `-0.1549` maxDD `-4.8135`
- `market_context_high->crypto_alt_1h` score `-2.7072` n `114` status `ready` deltaP `-7.9814` edge `-0.0375` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-7.2082` n `106` status `ready` deltaP `-5.7755` edge `-0.0863` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
