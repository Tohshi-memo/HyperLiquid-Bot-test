# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T23:07:40.025453+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8814`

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

- `market_context_high->commodity_4h` score `-0.3624` n `109` status `ready` deltaP `9.0373` edge `0.0105` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4446` n `109` status `ready` deltaP `-1.806` edge `0.0015` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5096` n `109` status `ready` deltaP `0.6276` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.5657` n `103` status `ready` deltaP `3.5537` edge `0.0203` maxDD `-2.2908`
- `market_context_high->metal_1h` score `-0.5969` n `109` status `ready` deltaP `0.4779` edge `-0.0044` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8978` n `109` status `ready` deltaP `-8.6579` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.2008` n `109` status `ready` deltaP `-1.9803` edge `-0.015` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3938` n `109` status `ready` deltaP `2.1496` edge `-0.0032` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5389` n `109` status `ready` deltaP `-12.6679` edge `-0.0091` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.6407` n `103` status `ready` deltaP `-0.5687` edge `-0.1067` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8184` n `109` status `ready` deltaP `-3.829` edge `-0.0727` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3688` n `109` status `ready` deltaP `-6.2627` edge `-0.0856` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5125` n `109` status `ready` deltaP `-15.4521` edge `-0.077` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.7767` n `109` status `ready` deltaP `-18.322` edge `-0.1652` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9572` n `103` status `ready` deltaP `-0.8901` edge `-0.0213` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0923` n `109` status `ready` deltaP `-2.9034` edge `-0.1976` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4125` n `103` status `ready` deltaP `-19.8449` edge `-0.0833` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9179` n `109` status `ready` deltaP `1.9943` edge `-0.1646` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.9949` n `103` status `ready` deltaP `-31.7006` edge `-1.0868` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.5903` n `103` status `ready` deltaP `-24.7059` edge `-1.374` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
