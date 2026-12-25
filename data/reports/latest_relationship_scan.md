# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T06:52:50.991507+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `11170`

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

- `market_context_high->metal_24h` score `-0.0728` n `140` status `ready` deltaP `8.569` edge `0.0446` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3194` n `140` status `ready` deltaP `4.8974` edge `0.0051` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5114` n `140` status `ready` deltaP `1.1976` edge `-0.0012` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5399` n `140` status `ready` deltaP `9.314` edge `-0.0004` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.688` n `140` status `ready` deltaP `-0.5988` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9413` n `140` status `ready` deltaP `0.9078` edge `0.0066` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9597` n `140` status `ready` deltaP `-1.1549` edge `-0.0088` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1692` n `140` status `ready` deltaP `-6.4808` edge `0.001` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.2604` n `140` status `ready` deltaP `-2.0822` edge `0.0044` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6633` n `140` status `ready` deltaP `-0.1816` edge `-0.0031` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.725` n `140` status `ready` deltaP `-9.9` edge `-0.0261` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9965` n `140` status `ready` deltaP `-5.7357` edge `-0.0301` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.5982` n `140` status `ready` deltaP `2.5125` edge `-0.1707` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.7162` n `140` status `ready` deltaP `1.0013` edge `-0.1317` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.869` n `140` status `ready` deltaP `-0.9272` edge `-0.0144` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-3.8713` n `140` status `ready` deltaP `-1.7146` edge `0.0448` maxDD `-23.0422`
- `market_context_high->crypto_alt_1h` score `-4.8807` n `140` status `ready` deltaP `-7.3268` edge `-0.0911` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0225` n `140` status `ready` deltaP `-5.1498` edge `-0.1022` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.7143` n `140` status `ready` deltaP `-6.7151` edge `-0.1165` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.7735` n `140` status `ready` deltaP `-16.3469` edge `-0.9414` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
