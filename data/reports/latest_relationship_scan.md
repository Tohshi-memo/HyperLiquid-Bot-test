# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T23:52:30.640535+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10463`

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

- `market_context_high->metal_24h` score `0.0978` n `136` status `ready` deltaP `9.426` edge `0.0531` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.303` n `140` status `ready` deltaP `5.0471` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5239` n `140` status `ready` deltaP `0.8982` edge `-0.0008` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5435` n `140` status `ready` deltaP `8.946` edge `0.0016` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.664` n `140` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7773` n `140` status `ready` deltaP `3.2665` edge `0.0119` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9924` n `140` status `ready` deltaP `-1.7537` edge `-0.009` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1807` n `140` status `ready` deltaP `-6.7161` edge `0.0011` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5139` n `136` status `ready` deltaP `-5.1266` edge `-0.0078` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8265` n `140` status `ready` deltaP `-2.0863` edge `-0.004` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.6619` n `140` status `ready` deltaP `-9.5253` edge `-0.0205` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8982` n `140` status `ready` deltaP `-4.8375` edge `-0.0279` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.1593` n `140` status `ready` deltaP `4.7125` edge `-0.1291` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.413` n `140` status `ready` deltaP `2.7527` edge `-0.1045` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8901` n `136` status `ready` deltaP `-1.2357` edge `-0.0141` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.7475` n `136` status `ready` deltaP `-4.1463` edge `-0.1139` maxDD `-24.3688`
- `market_context_high->crypto_alt_1h` score `-4.8159` n `140` status `ready` deltaP `-6.8777` edge `-0.0887` maxDD `-14.6755`
- `market_context_high->equity_24h` score `-4.9663` n `136` status `ready` deltaP `-3.0024` edge `-0.087` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.5609` n `140` status `ready` deltaP `-5.9666` edge `-0.1087` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.0838` n `136` status `ready` deltaP `-18.0556` edge `-1.098` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
