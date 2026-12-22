# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T03:37:33.551750+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8574`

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

- `market_context_high->metal_24h` score `-0.0981` n `103` status `ready` deltaP `6.5939` edge `0.039` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.326` n `109` status `ready` deltaP `9.3422` edge `0.0115` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.447` n `109` status `ready` deltaP `-1.806` edge `0.0012` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4916` n `109` status `ready` deltaP `0.7773` edge `-0.0031` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5742` n `109` status `ready` deltaP `0.6276` edge `-0.0025` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8908` n `109` status `ready` deltaP `-8.5082` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1089` n `109` status `ready` deltaP `-1.2181` edge `-0.0083` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2993` n `109` status `ready` deltaP `2.9118` edge `-0.0004` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5388` n `109` status `ready` deltaP `-12.5154` edge `-0.0101` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8613` n `109` status `ready` deltaP `-3.9787` edge `-0.0772` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8794` n `103` status `ready` deltaP `-3.1031` edge `-0.1204` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.4598` n `109` status `ready` deltaP `-15.003` edge `-0.0756` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4707` n `109` status `ready` deltaP `-6.7118` edge `-0.0911` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.6069` n `103` status `ready` deltaP `2.0041` edge `-0.0114` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.7633` n `109` status `ready` deltaP `-18.1696` edge `-0.1645` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.2289` n `109` status `ready` deltaP `-3.9704` edge `-0.208` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6851` n `103` status `ready` deltaP `-21.8716` edge `-0.0925` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.487` n `109` status `ready` deltaP `-0.1399` edge `-0.1978` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3254` n `103` status `ready` deltaP `-24.4421` edge `-1.3418` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.6201` n `103` status `ready` deltaP `-33.7413` edge `-1.1253` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
