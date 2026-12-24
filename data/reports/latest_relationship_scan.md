# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T20:22:35.220477+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10529`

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

- `market_context_high->metal_24h` score `0.2032` n `130` status `ready` deltaP `10.024` edge `0.0579` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2166` n `140` status `ready` deltaP `6.5441` edge `0.0073` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.446` n `140` status `ready` deltaP `2.2455` edge `0.0002` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5766` n `140` status `ready` deltaP `8.4887` edge `0.0004` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6521` n `140` status `ready` deltaP `-0.1497` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6857` n `140` status `ready` deltaP `4.6385` edge `0.0145` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0173` n `140` status `ready` deltaP `-2.2028` edge `-0.0092` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1018` n `140` status `ready` deltaP `-5.649` edge `0.0041` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5245` n `130` status `ready` deltaP `-5.1816` edge `-0.0088` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8497` n `140` status `ready` deltaP `-2.3911` edge `-0.0039` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4293` n `140` status `ready` deltaP `-8.4582` edge `0.0022` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6129` n `140` status `ready` deltaP `-3.0411` edge `-0.0161` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8105` n `140` status `ready` deltaP `5.7796` edge `-0.0915` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2242` n `140` status `ready` deltaP `3.8197` edge `-0.0874` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9203` n `130` status `ready` deltaP `-1.4183` edge `-0.0154` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.0478` n `130` status `ready` deltaP `-2.2837` edge `-0.106` maxDD `-20.8176`
- `market_context_high->crypto_alt_1h` score `-4.5198` n `140` status `ready` deltaP `-5.3807` edge `-0.074` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.1963` n `140` status `ready` deltaP `-4.6193` edge `-0.0873` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.3158` n `130` status `ready` deltaP `-5.2083` edge `-0.1171` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.4112` n `130` status `ready` deltaP `-19.5513` edge `-1.13` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
