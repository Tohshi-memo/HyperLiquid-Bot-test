# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T10:22:33.112703+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10547`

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

- `market_context_high->metal_24h` score `-0.1702` n `116` status `ready` deltaP `7.6448` edge `0.035` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3637` n `145` status `ready` deltaP `4.7553` edge `0.0033` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6447` n `145` status `ready` deltaP `-0.6762` edge `-0.0033` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.6729` n `145` status `ready` deltaP `-0.286` edge `-0.0023` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-0.9714` n `145` status `ready` deltaP `0.737` edge `0.0045` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1708` n `145` status `ready` deltaP `5.7528` edge `-0.005` maxDD `-2.8067`
- `market_context_high->index_4h` score `-1.5076` n `145` status `ready` deltaP `-3.546` edge `0.0057` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.6784` n `145` status `ready` deltaP `-3.1995` edge `-0.0115` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8087` n `145` status `ready` deltaP `-2.254` edge `-0.0014` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8735` n `116` status `ready` deltaP `-10.7519` edge `-0.0164` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.588` n `145` status `ready` deltaP `6.8787` edge `-0.0703` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-2.9909` n `145` status `ready` deltaP `5.4699` edge `-0.0685` maxDD `-22.1134`
- `market_context_high->equity_4h` score `-3.2971` n `145` status `ready` deltaP `-6.6894` edge `0.0271` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-3.4024` n `145` status `ready` deltaP `-6.7871` edge `-0.0424` maxDD `-10.3376`
- `market_context_high->commodity_24h` score `-3.4176` n `116` status `ready` deltaP `0.1616` edge `-0.0758` maxDD `-11.1392`
- `market_context_high->fx_24h` score `-4.4268` n `116` status `ready` deltaP `-6.3099` edge `-0.025` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6975` n `145` status `ready` deltaP `-5.3221` edge `-0.0892` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.8397` n `145` status `ready` deltaP `-7.2682` edge `-0.1153` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.5422` n `116` status `ready` deltaP `-11.2428` edge `-0.2341` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.5879` n `116` status `ready` deltaP `-25.1556` edge `-1.3895` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
