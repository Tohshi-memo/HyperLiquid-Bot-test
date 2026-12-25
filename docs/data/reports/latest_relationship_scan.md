# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T05:37:32.529630+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10826`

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

- `market_context_high->metal_24h` score `-0.1474` n `140` status `ready` deltaP `7.8757` edge `0.043` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3357` n `140` status `ready` deltaP `4.598` edge `0.005` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5028` n `140` status `ready` deltaP `1.3473` edge `-0.0011` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5275` n `140` status `ready` deltaP `9.314` edge `0.0012` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.664` n `140` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9042` n `140` status `ready` deltaP `1.5166` edge `0.0073` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9434` n `140` status `ready` deltaP `-0.8555` edge `-0.0087` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2135` n `140` status `ready` deltaP `-7.2418` edge `0.0004` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.3168` n `140` status `ready` deltaP `-2.7755` edge `0.0018` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6669` n `140` status `ready` deltaP `-0.1816` edge `-0.0034` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.8044` n `140` status `ready` deltaP `-10.661` edge `-0.0312` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9461` n `140` status `ready` deltaP `-5.2866` edge `-0.0289` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.5723` n `140` status `ready` deltaP `2.6647` edge `-0.1684` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.6455` n `140` status `ready` deltaP `1.7624` edge `-0.1277` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8666` n `140` status `ready` deltaP `-0.9272` edge `-0.0142` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-4.0749` n `140` status `ready` deltaP `-1.7146` edge `0.0187` maxDD `-23.0422`
- `market_context_high->crypto_alt_1h` score `-4.8399` n `140` status `ready` deltaP `-7.0274` edge `-0.0897` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0451` n `140` status `ready` deltaP `-5.1498` edge `-0.1051` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.7047` n `140` status `ready` deltaP `-6.7151` edge `-0.1157` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.9817` n `140` status `ready` deltaP `-16.3469` edge `-0.9681` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
