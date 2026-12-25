# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T01:22:27.773503+00:00`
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

- `market_context_high->metal_24h` score `-0.0455` n `136` status `ready` deltaP `8.3844` edge `0.0481` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.303` n `140` status `ready` deltaP `5.0471` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5005` n `140` status `ready` deltaP `1.3473` edge `-0.0008` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5268` n `140` status `ready` deltaP `9.2509` edge `0.0017` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6652` n `140` status `ready` deltaP `-0.2994` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.8389` n `140` status `ready` deltaP `2.3519` edge `0.0101` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9761` n `140` status `ready` deltaP `-1.4543` edge `-0.0089` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2155` n `140` status `ready` deltaP `-7.3258` edge `0.0007` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.4681` n `136` status `ready` deltaP `-4.6058` edge `-0.0054` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.7875` n `140` status `ready` deltaP `-1.6289` edge `-0.0038` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.7492` n `140` status `ready` deltaP `-10.4399` edge `-0.0256` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.879` n `140` status `ready` deltaP `-4.8375` edge `-0.0263` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.3713` n `140` status `ready` deltaP `3.9503` edge `-0.1512` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.5375` n `140` status `ready` deltaP `2.1429` edge `-0.1164` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9541` n `136` status `ready` deltaP `-1.9301` edge `-0.0148` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.6995` n `136` status `ready` deltaP `-3.9727` edge `-0.1089` maxDD `-24.3688`
- `market_context_high->crypto_alt_1h` score `-4.7332` n `140` status `ready` deltaP `-6.4286` edge `-0.0848` maxDD `-14.6755`
- `market_context_high->equity_24h` score `-4.7916` n `136` status `ready` deltaP `-3.0024` edge `-0.0646` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.5704` n `140` status `ready` deltaP `-6.1163` edge `-0.1085` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.0986` n `136` status `ready` deltaP `-18.0556` edge `-1.0999` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
