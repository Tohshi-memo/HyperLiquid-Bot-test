# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T21:52:33.731855+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8904`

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

- `market_context_high->commodity_1h` score `-0.4337` n `109` status `ready` deltaP `-1.6563` edge `0.0019` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4703` n `104` status `ready` deltaP `8.0793` edge `0.0079` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5096` n `109` status `ready` deltaP `0.6276` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.5544` n `101` status `ready` deltaP `3.7253` edge `0.0201` maxDD `-2.2908`
- `market_context_high->metal_1h` score `-0.5712` n `109` status `ready` deltaP `0.927` edge `-0.0041` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.8548` n `104` status `ready` deltaP `3.2247` edge `-0.0038` maxDD `-0.516`
- `market_context_high->index_1h` score `-0.9055` n `109` status `ready` deltaP `-8.8076` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.3379` n `104` status `ready` deltaP `-4.3621` edge `-0.0167` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.6361` n `101` status `ready` deltaP `-0.5097` edge `-0.1065` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6439` n `104` status `ready` deltaP `-14.5521` edge `-0.01` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7319` n `109` status `ready` deltaP `-3.2302` edge `-0.0656` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.2188` n `109` status `ready` deltaP `-5.9633` edge `-0.0751` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5173` n `109` status `ready` deltaP `-15.6018` edge `-0.0764` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.834` n `104` status `ready` deltaP `-19.6178` edge `-0.1639` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8767` n `101` status `ready` deltaP `-1.1222` edge `-0.0235` maxDD `-5.366`
- `market_context_high->crypto_alt_4h` score `-4.1943` n `104` status `ready` deltaP `-4.6553` edge `-0.199` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3962` n `101` status `ready` deltaP `-20.0164` edge `-0.0808` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1353` n `104` status `ready` deltaP `0.5511` edge `-0.1731` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.8027` n `101` status `ready` deltaP `-24.2445` edge `-1.3473` maxDD `-84.903`
- `market_context_high->equity_24h` score `-21.8528` n `101` status `ready` deltaP `-31.9491` edge `-1.0733` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
