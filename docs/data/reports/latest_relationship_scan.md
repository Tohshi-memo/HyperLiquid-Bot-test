# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T07:46:14.075119+00:00`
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

- `market_context_high->metal_24h` score `-0.0029` n `140` status `ready` deltaP `9.2622` edge `0.0458` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3349` n `140` status `ready` deltaP `4.598` edge `0.0051` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4865` n `140` status `ready` deltaP `1.6467` edge `-0.001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5841` n `140` status `ready` deltaP `8.7052` edge `-0.002` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6497` n `140` status `ready` deltaP `-0.1497` edge `-0.002` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9839` n `140` status `ready` deltaP `0.2989` edge `0.0052` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.987` n `140` status `ready` deltaP `-1.604` edge `-0.0093` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1313` n `140` status `ready` deltaP `-5.872` edge `0.0018` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.2057` n `140` status `ready` deltaP `-1.389` edge `0.0068` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6573` n `140` status `ready` deltaP `-0.1816` edge `-0.0026` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.652` n `140` status `ready` deltaP `-9.2912` edge `-0.0208` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9342` n `140` status `ready` deltaP `-5.1369` edge `-0.0289` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.6735` n `140` status `ready` deltaP `1.9037` edge `-0.1763` maxDD `-17.9215`
- `market_context_high->equity_24h` score `-3.688` n `140` status `ready` deltaP `-1.7146` edge `0.0683` maxDD `-23.0422`
- `market_context_high->crypto_alt_4h` score `-3.7892` n `140` status `ready` deltaP `0.3925` edge `-0.137` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8702` n `140` status `ready` deltaP `-0.9272` edge `-0.0145` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8483` n `140` status `ready` deltaP `-7.0274` edge `-0.0904` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0084` n `140` status `ready` deltaP `-5.1498` edge `-0.1004` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.6688` n `140` status `ready` deltaP `-6.4157` edge `-0.1147` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.5816` n `140` status `ready` deltaP `-16.3469` edge `-0.9168` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
