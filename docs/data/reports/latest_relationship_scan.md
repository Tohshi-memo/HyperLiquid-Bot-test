# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T14:07:33.160773+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10549`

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

- `market_context_high->metal_24h` score `-0.2357` n `114` status `ready` deltaP `7.6572` edge `0.0371` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3031` n `141` status `ready` deltaP `5.2406` edge `0.0049` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5602` n `141` status `ready` deltaP `0.3939` edge `-0.0021` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.6972` n `141` status `ready` deltaP `-0.654` edge `-0.0026` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.7617` n `141` status `ready` deltaP `5.9948` edge `-0.0067` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.7897` n `141` status `ready` deltaP `3.3439` edge `0.0098` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0799` n `141` status `ready` deltaP `-3.1055` edge `-0.0112` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1061` n `141` status `ready` deltaP `-5.4315` edge `0.0021` maxDD `-0.9491`
- `market_context_high->fx_4h` score `-1.9142` n `141` status `ready` deltaP `-3.1979` edge `-0.0039` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.9339` n `114` status `ready` deltaP `-11.6594` edge `-0.0181` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.2687` n `114` status `ready` deltaP `1.0691` edge `-0.0742` maxDD `-12.2365`
- `market_context_high->equity_4h` score `-2.4175` n `141` status `ready` deltaP `-8.2154` edge `0.0021` maxDD `-12.5811`
- `market_context_high->crypto_major_4h` score `-2.761` n `141` status `ready` deltaP `6.2208` edge `-0.0881` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-2.953` n `141` status `ready` deltaP `-5.0272` edge `-0.0312` maxDD `-9.1761`
- `market_context_high->crypto_alt_4h` score `-3.2962` n `141` status `ready` deltaP `4.1591` edge `-0.0989` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.5289` n `114` status `ready` deltaP `-7.3008` edge `-0.0269` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8024` n `141` status `ready` deltaP `-6.4382` edge `-0.0905` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.4829` n `141` status `ready` deltaP `-5.5474` edge `-0.105` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.7322` n `114` status `ready` deltaP `-12.2258` edge `-0.2519` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.0271` n `114` status `ready` deltaP `-25.6122` edge `-1.3917` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
