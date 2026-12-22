# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T11:52:38.933638+00:00`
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

- `market_context_high->metal_24h` score `0.2676` n `103` status `ready` deltaP `8.33` edge `0.0579` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4066` n `109` status `ready` deltaP `1.8252` edge `-0.003` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.5186` n `109` status `ready` deltaP `-2.7042` edge `-0.002` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5244` n `109` status `ready` deltaP `1.2264` edge `-0.0001` maxDD `-0.6911`
- `market_context_high->commodity_4h` score `-0.6186` n `109` status `ready` deltaP `7.6653` edge `-0.0017` maxDD `-0.4094`
- `market_context_high->index_1h` score `-0.7576` n `109` status `ready` deltaP `-6.113` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.8897` n `109` status `ready` deltaP `1.6782` edge `0.0005` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3041` n `109` status `ready` deltaP `2.9118` edge `-0.0008` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3286` n `109` status `ready` deltaP `-9.3142` edge `-0.0045` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8464` n `109` status `ready` deltaP `-4.1284` edge `-0.0743` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.3286` n `103` status `ready` deltaP `-6.4017` edge `-0.156` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.1544` n `109` status `ready` deltaP `-14.6635` edge `-0.1098` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.1925` n `109` status `ready` deltaP `-13.3563` edge `-0.0643` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4814` n `109` status `ready` deltaP `-7.0112` edge `-0.09` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5697` n `103` status `ready` deltaP `2.0041` edge `-0.0083` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0247` n `109` status `ready` deltaP `-3.2082` edge `-0.1869` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4769` n `103` status `ready` deltaP `-20.83` edge `-0.0821` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0626` n `109` status `ready` deltaP `0.4699` edge `-0.1665` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.1616` n `103` status `ready` deltaP `-28.3593` edge `-0.9563` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0275` n `103` status `ready` deltaP `-19.9282` edge `-1.2055` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
