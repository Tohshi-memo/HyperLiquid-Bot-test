# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T07:07:33.462076+00:00`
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

- `market_context_high->metal_24h` score `-0.0553` n `140` status `ready` deltaP `8.7423` edge `0.0449` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3186` n `140` status `ready` deltaP `4.8974` edge `0.0052` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5114` n `140` status `ready` deltaP `1.1976` edge `-0.0012` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5518` n `140` status `ready` deltaP `9.1618` edge `-0.0009` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.676` n `140` status `ready` deltaP `-0.4491` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9516` n `140` status `ready` deltaP `0.7556` edge `0.0063` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9605` n `140` status `ready` deltaP `-1.1549` edge `-0.0089` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1598` n `140` status `ready` deltaP `-6.3286` edge `0.0012` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.2467` n `140` status `ready` deltaP `-1.9089` edge `0.005` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6621` n `140` status `ready` deltaP `-0.1816` edge `-0.003` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.7062` n `140` status `ready` deltaP `-9.7478` edge `-0.0247` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9833` n `140` status `ready` deltaP `-5.586` edge `-0.03` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.617` n `140` status `ready` deltaP `2.3603` edge `-0.1721` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.7343` n `140` status `ready` deltaP `0.8491` edge `-0.133` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-3.8269` n `140` status `ready` deltaP `-1.7146` edge `0.0505` maxDD `-23.0422`
- `market_context_high->fx_24h` score `-3.869` n `140` status `ready` deltaP `-0.9272` edge `-0.0144` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8639` n `140` status `ready` deltaP `-7.1771` edge `-0.0907` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0193` n `140` status `ready` deltaP `-5.1498` edge `-0.1018` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.6988` n `140` status `ready` deltaP `-6.5654` edge `-0.1162` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.7267` n `140` status `ready` deltaP `-16.3469` edge `-0.9354` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
