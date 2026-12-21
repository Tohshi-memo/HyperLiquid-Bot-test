# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T23:52:29.247759+00:00`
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

- `market_context_high->commodity_4h` score `-0.411` n `109` status `ready` deltaP `8.58` edge `0.0095` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4353` n `109` status `ready` deltaP `-1.6563` edge `0.0017` maxDD `-0.3836`
- `market_context_high->metal_24h` score `-0.4785` n `103` status `ready` deltaP `4.0736` edge `0.0241` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.5467` n `109` status `ready` deltaP `0.1785` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6218` n `109` status `ready` deltaP `0.0288` edge `-0.0046` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.2056` n `109` status `ready` deltaP `-2.1328` edge `-0.0146` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3524` n `109` status `ready` deltaP `2.6069` edge `-0.0028` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5673` n `109` status `ready` deltaP `-13.1252` edge `-0.0097` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.6927` n `103` status `ready` deltaP `-1.0887` edge `-0.1099` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8246` n `109` status `ready` deltaP `-3.829` edge `-0.0735` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3808` n `109` status `ready` deltaP `-6.2627` edge `-0.0866` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5341` n `109` status `ready` deltaP `-15.6018` edge `-0.0778` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8152` n `109` status `ready` deltaP `-18.6269` edge `-0.1681` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8964` n `103` status `ready` deltaP `-0.3702` edge `-0.0197` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.159` n `109` status `ready` deltaP `-3.3607` edge `-0.2031` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4709` n `103` status `ready` deltaP `-20.3648` edge `-0.0847` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9987` n `109` status `ready` deltaP `1.6894` edge `-0.1693` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.0989` n `103` status `ready` deltaP `-32.2206` edge `-1.092` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.4939` n `103` status `ready` deltaP `-24.5326` edge `-1.3628` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
