# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T01:52:28.132839+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10427`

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

- `market_context_high->metal_24h` score `-0.0925` n `136` status `ready` deltaP `8.0372` edge `0.0465` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2937` n `140` status `ready` deltaP `5.1968` edge `0.0064` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5176` n `140` status `ready` deltaP `1.0479` edge `-0.001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5276` n `140` status `ready` deltaP `9.2509` edge `0.0016` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6521` n `140` status `ready` deltaP `-0.1497` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.8602` n `140` status `ready` deltaP `2.047` edge `0.0094` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9683` n `140` status `ready` deltaP `-1.3046` edge `-0.0089` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2329` n `140` status `ready` deltaP `-7.6307` edge `0.0005` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.4618` n `136` status `ready` deltaP `-4.6058` edge `-0.0046` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.7619` n `140` status `ready` deltaP `-1.3241` edge `-0.0037` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.7861` n `140` status `ready` deltaP `-10.7448` edge `-0.0283` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9138` n `140` status `ready` deltaP `-5.1369` edge `-0.0272` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.441` n `140` status `ready` deltaP `3.6455` edge `-0.1581` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.5846` n `140` status `ready` deltaP `1.838` edge `-0.1204` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9553` n `136` status `ready` deltaP `-1.9301` edge `-0.0149` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.6862` n `136` status `ready` deltaP `-3.9727` edge `-0.1072` maxDD `-24.3688`
- `market_context_high->crypto_alt_1h` score `-4.7296` n `140` status `ready` deltaP `-6.4286` edge `-0.0845` maxDD `-14.6755`
- `market_context_high->equity_24h` score `-4.737` n `136` status `ready` deltaP `-3.0024` edge `-0.0576` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.5692` n `140` status `ready` deltaP `-6.1163` edge `-0.1084` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.0791` n `136` status `ready` deltaP `-18.0556` edge `-1.0974` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
