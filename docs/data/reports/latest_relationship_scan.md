# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T03:22:42.983385+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->metal_24h` score `-0.1204` n `103` status `ready` deltaP `6.4203` edge `0.0383` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.3442` n `109` status `ready` deltaP `9.1897` edge `0.011` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.447` n `109` status `ready` deltaP `-1.806` edge `0.0012` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4928` n `109` status `ready` deltaP `0.7773` edge `-0.0032` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5844` n `109` status `ready` deltaP `0.4779` edge `-0.0028` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8908` n `109` status `ready` deltaP `-8.5082` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1207` n `109` status `ready` deltaP `-1.3706` edge `-0.0088` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3005` n `109` status `ready` deltaP `2.9118` edge `-0.0005` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5482` n `109` status `ready` deltaP `-12.6679` edge `-0.0103` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8589` n `109` status `ready` deltaP `-3.9787` edge `-0.0769` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8771` n `103` status `ready` deltaP `-3.1031` edge `-0.1201` maxDD `-2.3222`
- `market_context_high->crypto_major_1h` score `-3.4455` n `109` status `ready` deltaP `-6.5621` edge `-0.09` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4766` n `109` status `ready` deltaP `-15.1527` edge `-0.076` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.6129` n `103` status `ready` deltaP `2.0041` edge `-0.0119` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.7822` n `109` status `ready` deltaP `-18.322` edge `-0.1659` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.2093` n `109` status `ready` deltaP `-3.818` edge `-0.2065` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6839` n `103` status `ready` deltaP `-21.8716` edge `-0.0924` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.434` n `109` status `ready` deltaP `0.0125` edge `-0.1944` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3301` n `103` status `ready` deltaP `-24.4421` edge `-1.3424` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.6213` n `103` status `ready` deltaP `-33.7413` edge `-1.1254` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
