# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T20:07:27.029734+00:00`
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

- `market_context_high->commodity_1h` score `-0.3683` n `109` status `ready` deltaP `-0.6084` edge `0.0033` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.3876` n `103` status `ready` deltaP `8.7822` edge `0.0101` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5215` n `109` status `ready` deltaP `0.4779` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5548` n `109` status `ready` deltaP `1.2264` edge `-0.004` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-0.6795` n `100` status `ready` deltaP `3.0468` edge `0.0142` maxDD `-2.2908`
- `market_context_high->index_1h` score `-0.8619` n `109` status `ready` deltaP `-8.0591` edge `-0.0059` maxDD `-0.4036`
- `market_context_high->fx_4h` score `-0.8877` n `103` status `ready` deltaP `2.6522` edge `-0.0042` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3752` n `103` status `ready` deltaP `-5.0187` edge `-0.0171` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.5471` n `100` status `ready` deltaP `0.2877` edge `-0.1004` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6136` n `103` status `ready` deltaP `-14.0451` edge `-0.0095` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.6407` n `109` status `ready` deltaP `-2.4817` edge `-0.0589` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.0989` n `109` status `ready` deltaP `-5.3645` edge `-0.0691` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.3759` n `109` status `ready` deltaP `-14.7036` edge `-0.0706` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.7479` n `103` status `ready` deltaP `-19.1481` edge `-0.156` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9273` n `100` status `ready` deltaP `-2.0087` edge `-0.0274` maxDD `-5.252`
- `market_context_high->crypto_alt_4h` score `-4.0609` n `103` status `ready` deltaP `-4.73` edge `-0.1814` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3397` n `100` status `ready` deltaP `-19.6846` edge `-0.0783` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9126` n `103` status `ready` deltaP `1.0552` edge `-0.1579` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.5738` n `100` status `ready` deltaP `-24.0069` edge `-1.3569` maxDD `-82.2472`
- `market_context_high->equity_24h` score `-21.6945` n `100` status `ready` deltaP `-31.8302` edge `-1.0609` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
