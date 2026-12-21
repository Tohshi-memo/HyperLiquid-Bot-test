# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T21:22:33.813152+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8670`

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

- `market_context_high->commodity_1h` score `-0.4166` n `109` status `ready` deltaP `-1.3569` edge `0.0021` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4762` n `103` status `ready` deltaP `8.02` edge `0.0078` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.4856` n `109` status `ready` deltaP `0.927` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.5322` n `100` status `ready` deltaP `3.9133` edge `0.0207` maxDD `-2.2908`
- `market_context_high->metal_1h` score `-0.5548` n `109` status `ready` deltaP `1.2264` edge `-0.004` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.8869` n `103` status `ready` deltaP `2.6522` edge `-0.0041` maxDD `-0.516`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.3752` n `103` status `ready` deltaP `-5.0187` edge `-0.0171` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.6413` n `100` status `ready` deltaP `-0.5789` edge `-0.1067` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6587` n `103` status `ready` deltaP `-14.8073` edge `-0.0102` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7054` n `109` status `ready` deltaP `-2.9308` edge `-0.0642` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.1649` n `109` status `ready` deltaP `-5.6639` edge `-0.0726` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4778` n `109` status `ready` deltaP `-15.3024` edge `-0.0751` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.8196` n `100` status `ready` deltaP `-1.1421` edge `-0.0242` maxDD `-5.252`
- `market_context_high->equity_4h` score `-3.8453` n `103` status `ready` deltaP `-19.9103` edge `-0.1634` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1804` n `103` status `ready` deltaP `-4.8825` edge `-0.1957` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4005` n `100` status `ready` deltaP `-20.2045` edge `-0.0799` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0386` n `103` status `ready` deltaP `1.0552` edge `-0.1684` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.3905` n `100` status `ready` deltaP `-24.0069` edge `-1.3334` maxDD `-82.2472`
- `market_context_high->equity_24h` score `-21.8086` n `100` status `ready` deltaP `-32.1768` edge `-1.0681` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
