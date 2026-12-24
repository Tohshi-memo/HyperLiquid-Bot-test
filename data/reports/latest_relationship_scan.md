# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T14:37:32.229664+00:00`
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

- `market_context_high->metal_24h` score `-0.2257` n `113` status `ready` deltaP `7.768` edge `0.0372` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2742` n `140` status `ready` deltaP `5.6459` edge `0.0059` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5488` n `140` status `ready` deltaP `0.5988` edge `-0.002` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.6916` n `140` status `ready` deltaP `-0.5988` edge `-0.0025` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.7367` n `140` status `ready` deltaP `6.3545` edge `-0.0059` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.7557` n `140` status `ready` deltaP `3.8763` edge `0.0106` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0539` n `140` status `ready` deltaP `-2.8016` edge `-0.0099` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1331` n `140` status `ready` deltaP `-5.8014` edge `0.0011` maxDD `-0.9491`
- `market_context_high->fx_4h` score `-1.913` n `140` status `ready` deltaP `-3.1533` edge `-0.0041` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.9698` n `113` status `ready` deltaP `-12.1251` edge `-0.0196` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.2219` n `113` status `ready` deltaP `1.5348` edge `-0.0713` maxDD `-12.2365`
- `market_context_high->equity_4h` score `-2.48` n `140` status `ready` deltaP `-8.4582` edge `-0.0043` maxDD `-12.5811`
- `market_context_high->crypto_major_4h` score `-2.829` n `140` status `ready` deltaP `6.0845` edge `-0.0959` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-2.9198` n `140` status `ready` deltaP `-4.8375` edge `-0.0297` maxDD `-9.1761`
- `market_context_high->crypto_alt_4h` score `-3.3895` n `140` status `ready` deltaP `3.8197` edge `-0.1086` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.5875` n `113` status `ready` deltaP `-7.8985` edge `-0.0278` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8016` n `140` status `ready` deltaP `-6.4286` edge `-0.0905` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.4314` n `140` status `ready` deltaP `-5.2181` edge `-0.1029` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.8551` n `113` status `ready` deltaP `-12.7304` edge `-0.2643` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.1419` n `113` status `ready` deltaP `-25.742` edge `-1.4004` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
