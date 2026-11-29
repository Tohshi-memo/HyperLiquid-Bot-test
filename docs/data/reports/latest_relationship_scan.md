# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T12:52:26.454977+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9059`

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

- `market_context_high->equity_24h` score `0.9389` n `60` status `ready` deltaP `13.6806` edge `0.0067` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3633` n `60` status `ready` deltaP `28.6111` edge `0.0115` maxDD `-10.1198`
- `market_context_high->fx_1h` score `0.2626` n `87` status `ready` deltaP `8.2198` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.2206` n `60` status `ready` deltaP `9.6528` edge `0.0043` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.2203` n `60` status `ready` deltaP `11.4236` edge `-0.0051` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.0364` n `79` status `ready` deltaP `4.278` edge `0.0064` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3403` n `87` status `ready` deltaP `-0.5747` edge `0.0073` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3574` n `87` status `ready` deltaP `1.6226` edge `-0.0008` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.5249` n `79` status `ready` deltaP `0.2817` edge `0.0044` maxDD `-0.552`
- `market_context_high->index_1h` score `-0.6368` n `87` status `ready` deltaP `-3.7718` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8537` n `60` status `ready` deltaP `2.6736` edge `-0.0321` maxDD `-1.2804`
- `market_context_high->equity_1h` score `-1.0269` n `87` status `ready` deltaP `-0.8689` edge `-0.0328` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2079` n `87` status `ready` deltaP `-6.4715` edge `-0.0411` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.258` n `79` status `ready` deltaP `-20.2628` edge `0.0034` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.4162` n `79` status `ready` deltaP `-14.1594` edge `-0.1399` maxDD `-6.9605`
- `market_context_high->index_4h` score `-3.7866` n `79` status `ready` deltaP `-18.3081` edge `-0.0187` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.3797` n `87` status `ready` deltaP `-10.0265` edge `-0.1251` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-8.8014` n `79` status `ready` deltaP `-6.935` edge `-0.2101` maxDD `-24.836`
- `market_context_high->crypto_alt_4h` score `-18.234` n `79` status `ready` deltaP `-25.5712` edge `-0.5497` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-23.8599` n `60` status `ready` deltaP `-36.4236` edge `-0.7378` maxDD `-62.9493`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
