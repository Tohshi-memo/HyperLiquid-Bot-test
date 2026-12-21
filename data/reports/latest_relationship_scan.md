# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T22:07:32.393153+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8892`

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

- `market_context_high->commodity_1h` score `-0.4353` n `109` status `ready` deltaP `-1.6563` edge `0.0017` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4479` n `105` status `ready` deltaP `8.2839` edge `0.0084` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5227` n `109` status `ready` deltaP `0.4779` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5719` n `109` status `ready` deltaP `0.927` edge `-0.0042` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-0.6017` n `102` status `ready` deltaP `3.3745` edge `0.0185` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.8326` n `105` status `ready` deltaP `3.6368` edge `-0.0037` maxDD `-0.516`
- `market_context_high->index_1h` score `-0.9048` n `109` status `ready` deltaP `-8.8076` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.3091` n `105` status `ready` deltaP `-3.8676` edge `-0.0163` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.6122` n `102` status `ready` deltaP `-0.2753` edge `-0.105` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6201` n `105` status `ready` deltaP `-14.1551` edge `-0.0096` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7412` n `109` status `ready` deltaP `-3.3799` edge `-0.0658` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.2236` n `109` status `ready` deltaP `-5.9633` edge `-0.0755` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4981` n `109` status `ready` deltaP `-15.4521` edge `-0.0758` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8083` n `105` status `ready` deltaP `-19.1841` edge `-0.1635` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9475` n `102` status `ready` deltaP `-1.2693` edge `-0.0232` maxDD `-5.4501`
- `market_context_high->crypto_alt_4h` score `-4.172` n `105` status `ready` deltaP `-4.2857` edge `-0.1986` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.373` n `102` status `ready` deltaP `-19.6656` edge `-0.0812` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0905` n `105` status `ready` deltaP `0.8566` edge `-0.1714` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.86` n `102` status `ready` deltaP `-31.5594` edge `-1.0765` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.2028` n `102` status `ready` deltaP `-24.4775` edge `-1.3619` maxDD `-87.3813`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
