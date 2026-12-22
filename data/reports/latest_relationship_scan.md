# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T13:22:33.483862+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8274`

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

- `market_context_high->metal_24h` score `0.2916` n `103` status `ready` deltaP `8.33` edge `0.0599` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3934` n `109` status `ready` deltaP `1.9749` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.494` n `109` status `ready` deltaP `1.6755` edge `0.0008` maxDD `-0.6911`
- `market_context_high->commodity_1h` score `-0.5194` n `109` status `ready` deltaP `-2.5545` edge `-0.0031` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.7022` n `109` status `ready` deltaP `7.0556` edge `-0.0046` maxDD `-0.4094`
- `market_context_high->index_1h` score `-0.7132` n `109` status `ready` deltaP `-5.3645` edge `-0.0048` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.836` n `109` status `ready` deltaP `2.4404` edge `0.0023` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2773` n `109` status `ready` deltaP `3.2166` edge `-0.0006` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3168` n `109` status `ready` deltaP `-9.1618` edge `-0.004` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7233` n `109` status `ready` deltaP `-3.2302` edge `-0.0645` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.391` n `103` status `ready` deltaP `-6.4017` edge `-0.164` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.0522` n `109` status `ready` deltaP `-12.4581` edge `-0.0586` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.0844` n `109` status `ready` deltaP `-14.0537` edge `-0.1049` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.2776` n `109` status `ready` deltaP `-6.113` edge `-0.079` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.586` n `103` status `ready` deltaP `1.8305` edge `-0.0085` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0248` n `109` status `ready` deltaP `-3.3607` edge `-0.1859` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4409` n `103` status `ready` deltaP `-20.83` edge `-0.0791` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.112` n `109` status `ready` deltaP `0.3174` edge `-0.1696` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.6475` n `103` status `ready` deltaP `-27.3176` edge `-0.9204` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0369` n `103` status `ready` deltaP `-19.9282` edge `-1.2067` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
