# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T01:22:27.117831+00:00`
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

- `market_context_high->unknown_4h` score `17.8901` n `108` status `ready` deltaP `1.5018` edge `1.4875` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.55` n `90` status `ready` deltaP `12.5348` edge `0.1486` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `1.0921` n `90` status `ready` deltaP `21.875` edge `0.0202` maxDD `-2.6687`
- `market_context_high->index_24h` score `0.6109` n `90` status `ready` deltaP `9.9306` edge `0.0374` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3347` n `114` status `ready` deltaP `10.5683` edge `0.0008` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.4221` n `108` status `ready` deltaP `3.3424` edge `-0.0054` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5423` n `114` status `ready` deltaP `-2.5239` edge `-0.0015` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7256` n `114` status `ready` deltaP `-4.0656` edge `-0.0032` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.8475` n `114` status `ready` deltaP `-1.6467` edge `-0.0035` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.8877` n `114` status `ready` deltaP `-1.2816` edge `-0.0122` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-0.9553` n `108` status `ready` deltaP `9.3214` edge `0.2925` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.968` n `90` status `ready` deltaP `6.5625` edge `-0.0035` maxDD `-4.4816`
- `market_context_high->equity_4h` score `-1.041` n `108` status `ready` deltaP `-0.1185` edge `0.071` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-1.5916` n `114` status `ready` deltaP `-5.5836` edge `0.032` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5988` n `108` status `ready` deltaP `-13.8889` edge `0.0222` maxDD `-1.0997`
- `market_context_high->metal_4h` score `-1.6202` n `108` status `ready` deltaP `-6.1992` edge `-0.0082` maxDD `-1.5057`
- `market_context_high->index_4h` score `-1.775` n `108` status `ready` deltaP `-8.9205` edge `0.0067` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.697` n `114` status `ready` deltaP `-7.8317` edge `-0.0372` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-2.9176` n `90` status `ready` deltaP `-5.6944` edge `-0.1714` maxDD `-6.1751`
- `market_context_high->crypto_alt_4h` score `-6.995` n `108` status `ready` deltaP `-4.6748` edge `-0.0663` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
