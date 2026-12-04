# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T17:37:31.934088+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6807`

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

- `market_context_high->unknown_4h` score `297.8783` n `116` status `ready` deltaP `1.6296` edge `24.819` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7699` n `116` status `ready` deltaP `37.7455` edge `0.2382` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.504` n `116` status `ready` deltaP `15.7747` edge `1.4896` maxDD `-63.3858`
- `market_context_high->equity_24h` score `4.3511` n `116` status `ready` deltaP `12.051` edge `0.3019` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.7229` n `116` status `ready` deltaP `16.6053` edge `0.5873` maxDD `-24.836`
- `market_context_high->index_24h` score `1.0204` n `116` status `ready` deltaP `12.9191` edge `0.0516` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4122` n `116` status `ready` deltaP `11.878` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0092` n `116` status `ready` deltaP `19.7438` edge `0.0469` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1079` n `116` status `ready` deltaP `8.3789` edge `0.0013` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3391` n `116` status `ready` deltaP `1.9461` edge `-0.0003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6283` n `116` status `ready` deltaP `-4.1916` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6886` n `116` status `ready` deltaP `1.7912` edge `0.0986` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.846` n `116` status `ready` deltaP `-2.008` edge `0.0395` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.999` n `116` status `ready` deltaP `-7.5676` edge `-0.0149` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0539` n `116` status `ready` deltaP `-3.2882` edge `-0.0204` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1525` n `116` status `ready` deltaP `-1.7399` edge `0.067` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9131` n `116` status `ready` deltaP `-12.1899` edge `0.0108` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0762` n `116` status `ready` deltaP `-4.2433` edge `0.0176` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8046` n `116` status `ready` deltaP `-15.6329` edge `-0.0363` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6259` n `116` status `ready` deltaP `2.8736` edge `-0.1381` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
