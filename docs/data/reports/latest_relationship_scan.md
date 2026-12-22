# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T17:00:02.337241+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8365`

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

- `market_context_high->metal_24h` score `0.24` n `103` status `ready` deltaP `8.33` edge `0.0556` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4758` n `113` status `ready` deltaP `1.0545` edge `-0.0031` maxDD `-0.4866`
- `market_context_high->commodity_1h` score `-0.6244` n `113` status `ready` deltaP `-3.5729` edge `-0.0071` maxDD `-0.5975`
- `market_context_high->metal_4h` score `-0.8155` n `109` status `ready` deltaP `2.7453` edge `0.0029` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-1.0205` n `109` status `ready` deltaP `4.9214` edge `-0.0169` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.0266` n `113` status `ready` deltaP `-0.4425` edge `-0.0053` maxDD `-0.8509`
- `market_context_high->fx_4h` score `-1.1823` n `109` status `ready` deltaP `4.2837` edge `0.0002` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.252` n `113` status `ready` deltaP `-7.073` edge `-0.0063` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.3515` n `109` status `ready` deltaP `-9.6191` edge `-0.0054` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.1535` n `113` status `ready` deltaP `-5.3031` edge `-0.0831` maxDD `-8.6113`
- `market_context_high->commodity_24h` score `-2.4901` n `103` status `ready` deltaP `-6.4017` edge `-0.1767` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0171` n `109` status `ready` deltaP `-13.7489` edge `-0.0983` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.5653` n `113` status `ready` deltaP `-13.7698` edge `-0.0718` maxDD `-5.3473`
- `market_context_high->fx_24h` score `-3.6246` n `103` status `ready` deltaP `1.4832` edge `-0.0094` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.91` n `109` status `ready` deltaP `-2.2936` edge `-0.1783` maxDD `-18.6158`
- `market_context_high->crypto_major_1h` score `-3.9376` n `113` status `ready` deltaP `-8.2706` edge `-0.0917` maxDD `-8.8369`
- `market_context_high->index_24h` score `-4.358` n `103` status `ready` deltaP `-20.4828` edge `-0.0745` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8766` n `109` status `ready` deltaP `1.3845` edge `-0.1571` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.481` n `103` status `ready` deltaP `-24.8871` edge `-0.8394` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.4426` n `103` status `ready` deltaP `-20.2754` edge `-1.2564` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
