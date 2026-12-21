# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T20:37:29.244145+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9089`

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

- `market_context_high->commodity_1h` score `-0.3878` n `109` status `ready` deltaP `-0.9078` edge `0.0028` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.424` n `103` status `ready` deltaP `8.4774` edge `0.0091` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5096` n `109` status `ready` deltaP `0.6276` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5462` n `109` status `ready` deltaP `1.3761` edge `-0.0039` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-0.6193` n `100` status `ready` deltaP `3.3934` edge `0.0169` maxDD `-2.2908`
- `market_context_high->index_1h` score `-0.8791` n `109` status `ready` deltaP `-8.3585` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->fx_4h` score `-0.8877` n `103` status `ready` deltaP `2.6522` edge `-0.0042` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3752` n `103` status `ready` deltaP `-5.0187` edge `-0.0171` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.5846` n `100` status `ready` deltaP `-0.0589` edge `-0.1029` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.631` n `103` status `ready` deltaP `-14.35` edge `-0.0097` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.661` n `109` status `ready` deltaP `-2.6314` edge `-0.0605` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.1085` n `109` status `ready` deltaP `-5.3645` edge `-0.0699` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4154` n `109` status `ready` deltaP `-15.003` edge `-0.0719` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.7903` n `103` status `ready` deltaP `-19.453` edge `-0.1594` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.884` n `100` status `ready` deltaP `-1.662` edge `-0.0261` maxDD `-5.252`
- `market_context_high->crypto_alt_4h` score `-4.1054` n `103` status `ready` deltaP `-4.73` edge `-0.1871` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3608` n `100` status `ready` deltaP `-19.8579` edge `-0.0789` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9642` n `103` status `ready` deltaP `1.0552` edge `-0.1622` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.4903` n `100` status `ready` deltaP `-24.0069` edge `-1.3462` maxDD `-82.2472`
- `market_context_high->equity_24h` score `-21.7221` n `100` status `ready` deltaP `-31.8302` edge `-1.0632` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
