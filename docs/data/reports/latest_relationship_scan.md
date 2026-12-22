# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T13:37:33.346120+00:00`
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

- `market_context_high->metal_24h` score `0.294` n `103` status `ready` deltaP `8.33` edge `0.0601` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3934` n `109` status `ready` deltaP `1.9749` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.4948` n `109` status `ready` deltaP `1.6755` edge `0.0007` maxDD `-0.6911`
- `market_context_high->commodity_1h` score `-0.5218` n `109` status `ready` deltaP `-2.5545` edge `-0.0034` maxDD `-0.3836`
- `market_context_high->index_1h` score `-0.7132` n `109` status `ready` deltaP `-5.3645` edge `-0.0048` maxDD `-0.4036`
- `market_context_high->commodity_4h` score `-0.724` n `109` status `ready` deltaP `6.9031` edge `-0.0054` maxDD `-0.4094`
- `market_context_high->metal_4h` score `-0.8344` n `109` status `ready` deltaP `2.4404` edge `0.0025` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2773` n `109` status `ready` deltaP `3.2166` edge `-0.0006` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3168` n `109` status `ready` deltaP `-9.1618` edge `-0.004` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7256` n `109` status `ready` deltaP `-3.2302` edge `-0.0648` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.4019` n `103` status `ready` deltaP `-6.4017` edge `-0.1654` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.0522` n `109` status `ready` deltaP `-12.4581` edge `-0.0586` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.0805` n `109` status `ready` deltaP `-14.0537` edge `-0.1044` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.2704` n `109` status `ready` deltaP `-6.113` edge `-0.0784` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.6023` n `103` status `ready` deltaP `1.6569` edge `-0.0087` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0318` n `109` status `ready` deltaP `-3.3607` edge `-0.1868` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4349` n `103` status `ready` deltaP `-20.83` edge `-0.0786` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1312` n `109` status `ready` deltaP `0.3174` edge `-0.1712` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.5604` n `103` status `ready` deltaP `-27.144` edge `-0.9143` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0494` n `103` status `ready` deltaP `-19.9282` edge `-1.2083` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
