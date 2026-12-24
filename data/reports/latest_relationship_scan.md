# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T16:07:30.749232+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10539`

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

- `market_context_high->metal_1h` score `-0.2843` n `140` status `ready` deltaP `5.4962` edge `0.0056` maxDD `-0.9622`
- `market_context_high->metal_24h` score `-0.4422` n `113` status `ready` deltaP `6.7263` edge `0.0261` maxDD `-3.6233`
- `market_context_high->index_1h` score `-0.5348` n `140` status `ready` deltaP `0.7485` edge `-0.0012` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6966` n `140` status `ready` deltaP `6.8119` edge `-0.0038` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.7167` n `140` status `ready` deltaP `-0.8982` edge `-0.0026` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7187` n `140` status `ready` deltaP `4.3336` edge `0.0123` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0827` n `140` status `ready` deltaP `-3.2507` edge `-0.0106` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1191` n `140` status `ready` deltaP `-5.8014` edge `0.0029` maxDD `-0.9491`
- `market_context_high->fx_4h` score `-1.9154` n `140` status `ready` deltaP `-3.1533` edge `-0.0043` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.9714` n `113` status `ready` deltaP `-12.1251` edge `-0.0198` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.1377` n `113` status `ready` deltaP `2.4029` edge `-0.0663` maxDD `-12.2365`
- `market_context_high->equity_4h` score `-2.3989` n `140` status `ready` deltaP `-8.4582` edge `0.0061` maxDD `-12.5811`
- `market_context_high->crypto_major_4h` score `-2.8001` n `140` status `ready` deltaP `6.0845` edge `-0.0922` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-2.8562` n `140` status `ready` deltaP `-4.6878` edge `-0.0254` maxDD `-9.1761`
- `market_context_high->crypto_alt_4h` score `-3.3263` n `140` status `ready` deltaP `3.8197` edge `-0.1005` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.5887` n `113` status `ready` deltaP `-7.8985` edge `-0.0279` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8184` n `140` status `ready` deltaP `-6.4286` edge `-0.0919` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.465` n `140` status `ready` deltaP `-5.2181` edge `-0.1057` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.9932` n `113` status `ready` deltaP `-12.7304` edge `-0.282` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-36.0088` n `113` status `ready` deltaP `-26.7837` edge `-1.4657` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
