# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T02:07:58.927472+00:00`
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

- `market_context_high->metal_24h` score `-0.1124` n `136` status `ready` deltaP `7.8635` edge `0.046` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2851` n `140` status `ready` deltaP `5.3465` edge `0.0065` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5262` n `140` status `ready` deltaP `0.8982` edge `-0.0011` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5276` n `140` status `ready` deltaP `9.2509` edge `0.0016` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6521` n `140` status `ready` deltaP `-0.1497` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.8705` n `140` status `ready` deltaP `1.8946` edge `0.0091` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9597` n `140` status `ready` deltaP `-1.1549` edge `-0.0088` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2424` n `140` status `ready` deltaP `-7.7831` edge `0.0003` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.4595` n `136` status `ready` deltaP `-4.6058` edge `-0.0043` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.7497` n `140` status `ready` deltaP `-1.1716` edge `-0.0037` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.805` n `140` status `ready` deltaP `-10.8972` edge `-0.0297` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9198` n `140` status `ready` deltaP `-5.1369` edge `-0.0277` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.4785` n `140` status `ready` deltaP `3.493` edge `-0.1619` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.6105` n `140` status `ready` deltaP `1.6856` edge `-0.1227` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9565` n `136` status `ready` deltaP `-1.9301` edge `-0.015` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.68` n `136` status `ready` deltaP `-3.9727` edge `-0.1064` maxDD `-24.3688`
- `market_context_high->equity_24h` score `-4.7136` n `136` status `ready` deltaP `-3.0024` edge `-0.0546` maxDD `-23.0422`
- `market_context_high->crypto_alt_1h` score `-4.7512` n `140` status `ready` deltaP `-6.5783` edge `-0.0853` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.5968` n `140` status `ready` deltaP `-6.266` edge `-0.1097` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.0768` n `136` status `ready` deltaP `-18.0556` edge `-1.0971` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
