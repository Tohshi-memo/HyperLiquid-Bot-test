# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T08:07:30.726229+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8298`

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

- `market_context_high->metal_24h` score `0.2208` n `103` status `ready` deltaP `8.33` edge `0.054` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.4288` n `109` status `ready` deltaP `8.7324` edge `0.007` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.4293` n `109` status `ready` deltaP `1.5258` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.4337` n `109` status `ready` deltaP `-1.5066` edge `0.0009` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.4987` n `109` status `ready` deltaP `1.6755` edge `0.0002` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7802` n `109` status `ready` deltaP `-6.5621` edge `-0.0054` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.9276` n `109` status `ready` deltaP `1.0685` edge `-0.0003` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4061` n `109` status `ready` deltaP `-10.5337` edge `-0.0063` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8534` n `109` status `ready` deltaP `-4.2781` edge `-0.0742` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.091` n `103` status `ready` deltaP `-5.0128` edge `-0.1348` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.1637` n `109` status `ready` deltaP `-13.2066` edge `-0.0629` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.3631` n `109` status `ready` deltaP `-16.1879` edge `-0.1264` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.5042` n `109` status `ready` deltaP `-7.3106` edge `-0.0899` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5745` n `103` status `ready` deltaP `2.0041` edge `-0.0087` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.1226` n `109` status `ready` deltaP `-3.6656` edge `-0.1964` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5441` n `103` status `ready` deltaP `-20.83` edge `-0.0877` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.3814` n `109` status `ready` deltaP `-0.1399` edge `-0.189` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.3802` n `103` status `ready` deltaP `-21.4907` edge `-1.2403` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-21.4163` n `103` status `ready` deltaP `-30.9635` edge `-1.0435` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
