# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T01:37:31.942622+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9296`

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

- `market_context_high->commodity_24h` score `0.0455` n `67` status `ready` deltaP `13.4638` edge `-0.0033` maxDD `-1.45`
- `market_context_high->commodity_4h` score `-0.0176` n `100` status `ready` deltaP `11.6849` edge `0.0208` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2506` n `103` status `ready` deltaP `1.0826` edge `0.0066` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6143` n `103` status `ready` deltaP `-0.1872` edge `-0.0022` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7373` n `103` status `ready` deltaP `-2.1289` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.855` n `100` status `ready` deltaP `3.2055` edge `-0.0037` maxDD `-0.516`
- `market_context_high->fx_24h` score `-1.3573` n `67` status `ready` deltaP `1.9307` edge `-0.0247` maxDD `-1.4354`
- `market_context_high->index_4h` score `-1.3609` n `100` status `ready` deltaP `-9.9026` edge `-0.0054` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.4575` n `103` status `ready` deltaP `-9.7465` edge `-0.0056` maxDD `-0.4036`
- `market_context_high->metal_24h` score `-1.5761` n `67` status `ready` deltaP `-9.3316` edge `0.022` maxDD `-2.2908`
- `market_context_high->crypto_alt_1h` score `-1.6429` n `103` status `ready` deltaP `-2.576` edge `-0.0636` maxDD `-6.388`
- `market_context_high->metal_4h` score `-2.2366` n `100` status `ready` deltaP `-6.8158` edge `-0.0152` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.6931` n `103` status `ready` deltaP `-3.7718` edge `-0.0687` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.152` n `103` status `ready` deltaP `-13.408` edge `-0.0615` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.218` n `67` status `ready` deltaP `-31.1036` edge `-0.0543` maxDD `-1.4056`
- `market_context_high->equity_4h` score `-3.4827` n `100` status `ready` deltaP `-17.3379` edge `-0.1262` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.8864` n `100` status `ready` deltaP `-4.5327` edge `-0.1653` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.7932` n `100` status `ready` deltaP `1.032` edge `-0.1478` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-11.9901` n `67` status `ready` deltaP `-12.0202` edge `-0.8607` maxDD `-41.0422`
- `market_context_high->equity_24h` score `-14.6016` n `67` status `ready` deltaP `-44.673` edge `-1.0456` maxDD `-24.2863`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
