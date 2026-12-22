# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T01:22:34.192746+00:00`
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

- `market_context_high->metal_24h` score `-0.3143` n `103` status `ready` deltaP `5.0314` edge `0.0314` maxDD `-2.2908`
- `market_context_high->commodity_1h` score `-0.4477` n `109` status `ready` deltaP `-1.806` edge `0.0011` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4766` n `109` status `ready` deltaP `7.9702` edge `0.0081` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5323` n `109` status `ready` deltaP `0.3282` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5906` n `109` status `ready` deltaP `0.4779` edge `-0.0036` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1726` n `109` status `ready` deltaP `-1.8279` edge `-0.0124` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3271` n `109` status `ready` deltaP `2.7593` edge `-0.0017` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5902` n `109` status `ready` deltaP `-13.43` edge `-0.0106` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.7932` n `103` status `ready` deltaP `-2.0614` edge `-0.1163` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8161` n `109` status `ready` deltaP `-3.6793` edge `-0.0734` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3508` n `109` status `ready` deltaP `-6.113` edge `-0.0851` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4874` n `109` status `ready` deltaP `-15.3024` edge `-0.0759` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.7792` n `103` status `ready` deltaP `0.6152` edge `-0.0165` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8443` n `109` status `ready` deltaP `-18.9318` edge `-0.1698` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1999` n `109` status `ready` deltaP `-3.818` edge `-0.2053` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.599` n `103` status `ready` deltaP `-21.3508` edge `-0.0888` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.159` n `109` status `ready` deltaP `1.0796` edge `-0.1786` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.3841` n `103` status `ready` deltaP `-33.2204` edge `-1.1091` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.4198` n `103` status `ready` deltaP `-24.4421` edge `-1.3539` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
