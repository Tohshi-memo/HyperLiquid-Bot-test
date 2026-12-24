# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T21:07:29.295116+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10485`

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

- `market_context_high->metal_24h` score `0.2485` n `133` status `ready` deltaP `10.4402` edge `0.0589` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2174` n `140` status `ready` deltaP `6.5441` edge `0.0072` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.446` n `140` status `ready` deltaP `2.2455` edge `0.0002` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5648` n `140` status `ready` deltaP `8.6411` edge `0.0009` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6269` n `140` status `ready` deltaP `0.1497` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6991` n `140` status `ready` deltaP `4.486` edge `0.0138` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9994` n `140` status `ready` deltaP `-1.9034` edge `-0.0089` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1065` n `140` status `ready` deltaP `-5.649` edge `0.0035` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5645` n `133` status `ready` deltaP `-5.8753` edge `-0.0093` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8375` n `140` status `ready` deltaP `-2.2387` edge `-0.0039` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4668` n `140` status `ready` deltaP `-8.4582` edge `-0.0026` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6297` n `140` status `ready` deltaP `-3.1908` edge `-0.0165` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8175` n `140` status `ready` deltaP `5.7796` edge `-0.0924` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2218` n `140` status `ready` deltaP `3.8197` edge `-0.0871` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8383` n `133` status `ready` deltaP `-0.603` edge `-0.014` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.432` n `133` status `ready` deltaP `-3.1511` edge `-0.1139` maxDD `-22.6637`
- `market_context_high->crypto_alt_1h` score `-4.5054` n `140` status `ready` deltaP `-5.231` edge `-0.0738` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.1771` n `140` status `ready` deltaP `-4.4696` edge `-0.0867` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.2112` n `133` status `ready` deltaP `-4.0805` edge `-0.1112` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.1572` n `133` status `ready` deltaP `-18.5973` edge `-1.1038` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
