# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T23:37:44.303505+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->commodity_4h` score `-0.3952` n `109` status `ready` deltaP `8.7324` edge `0.0098` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4353` n `109` status `ready` deltaP `-1.6563` edge `0.0017` maxDD `-0.3836`
- `market_context_high->metal_24h` score `-0.508` n `103` status `ready` deltaP `3.9003` edge `0.0228` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.5347` n `109` status `ready` deltaP `0.3282` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6132` n `109` status `ready` deltaP `0.1785` edge `-0.0045` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8978` n `109` status `ready` deltaP `-8.6579` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.208` n `109` status `ready` deltaP `-2.1328` edge `-0.0149` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3658` n `109` status `ready` deltaP `2.4544` edge `-0.0029` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5579` n `109` status `ready` deltaP `-12.9727` edge `-0.0095` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.6752` n `103` status `ready` deltaP `-0.9153` edge `-0.1088` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8363` n `109` status `ready` deltaP `-3.9787` edge `-0.074` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.4071` n `109` status `ready` deltaP `-6.4124` edge `-0.0878` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5377` n `109` status `ready` deltaP `-15.6018` edge `-0.0781` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8121` n `109` status `ready` deltaP `-18.6269` edge `-0.1677` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9163` n `103` status `ready` deltaP `-0.5435` edge `-0.0202` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.144` n `109` status `ready` deltaP `-3.2082` edge `-0.2022` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4523` n `103` status `ready` deltaP `-20.1915` edge `-0.0843` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9975` n `109` status `ready` deltaP `1.6894` edge `-0.1692` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.0718` n `103` status `ready` deltaP `-32.0473` edge `-1.0909` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.5442` n `103` status `ready` deltaP `-24.7059` edge `-1.3681` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
