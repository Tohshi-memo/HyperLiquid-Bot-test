# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T06:52:39.764829+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8334`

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

- `market_context_high->metal_24h` score `0.18` n `103` status `ready` deltaP `8.33` edge `0.0506` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.3138` n `109` status `ready` deltaP `9.4946` edge `0.0115` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.3917` n `109` status `ready` deltaP `-0.9078` edge `0.0023` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.403` n `109` status `ready` deltaP `1.8252` edge `-0.0027` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5392` n `109` status `ready` deltaP `1.0767` edge `-0.001` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8222` n `109` status `ready` deltaP `-7.3106` edge `-0.0058` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.9765` n `109` status `ready` deltaP `0.4587` edge `-0.0025` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3091` n `109` status `ready` deltaP `2.7593` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4123` n `109` status `ready` deltaP `-10.5337` edge `-0.0071` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8332` n `109` status `ready` deltaP `-4.1284` edge `-0.0726` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.9874` n `103` status `ready` deltaP `-4.1448` edge `-0.1273` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.2584` n `109` status `ready` deltaP `-13.8054` edge `-0.0668` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.4466` n `109` status `ready` deltaP `-16.1879` edge `-0.1371` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.4622` n `109` status `ready` deltaP `-7.0112` edge `-0.0884` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5781` n `103` status `ready` deltaP `2.0041` edge `-0.009` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.3034` n `109` status `ready` deltaP `-4.4277` edge `-0.2145` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5609` n `103` status `ready` deltaP `-20.83` edge `-0.0891` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.7244` n `109` status `ready` deltaP `-0.9021` edge `-0.2125` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.7194` n `103` status `ready` deltaP `-22.3587` edge `-1.278` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-21.8314` n `103` status `ready` deltaP `-31.8315` edge `-1.0723` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
