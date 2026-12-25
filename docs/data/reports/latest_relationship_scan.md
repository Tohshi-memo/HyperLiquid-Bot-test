# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T08:07:33.861185+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10686`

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

- `market_context_high->metal_24h` score `0.0133` n `140` status `ready` deltaP `9.4355` edge `0.046` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3443` n `140` status `ready` deltaP `4.4483` edge `0.0049` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4779` n `140` status `ready` deltaP `1.7964` edge `-0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5951` n `140` status `ready` deltaP `8.553` edge `-0.0024` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6628` n `140` status `ready` deltaP `-0.2994` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9949` n `140` status `ready` deltaP `0.1467` edge `0.0048` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9955` n `140` status `ready` deltaP `-1.7537` edge `-0.0094` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1219` n `140` status `ready` deltaP `-5.7198` edge `0.002` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.192` n `140` status `ready` deltaP `-1.2157` edge `0.0074` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6561` n `140` status `ready` deltaP `-0.1816` edge `-0.0025` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.6355` n `140` status `ready` deltaP `-9.139` edge `-0.0197` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9198` n `140` status `ready` deltaP `-4.9872` edge `-0.0287` maxDD `-9.1761`
- `market_context_high->equity_24h` score `-3.6428` n `140` status `ready` deltaP `-1.7146` edge `0.0741` maxDD `-23.0422`
- `market_context_high->crypto_major_4h` score `-3.6986` n `140` status `ready` deltaP `1.7515` edge `-0.1785` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.8135` n `140` status `ready` deltaP `0.2403` edge `-0.1391` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8841` n `140` status `ready` deltaP `-1.1005` edge `-0.0145` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8615` n `140` status `ready` deltaP `-7.0274` edge `-0.0915` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0061` n `140` status `ready` deltaP `-5.1498` edge `-0.1001` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.7071` n `140` status `ready` deltaP `-6.7151` edge `-0.1159` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.5418` n `140` status `ready` deltaP `-16.3469` edge `-0.9117` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
