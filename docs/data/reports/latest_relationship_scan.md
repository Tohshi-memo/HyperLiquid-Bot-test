# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T16:37:41.283354+00:00`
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

- `market_context_high->metal_24h` score `0.2544` n `103` status `ready` deltaP `8.33` edge `0.0568` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4257` n `111` status `ready` deltaP `1.6481` edge `-0.0031` maxDD `-0.4687`
- `market_context_high->commodity_1h` score `-0.545` n `111` status `ready` deltaP `-2.696` edge `-0.0051` maxDD `-0.4101`
- `market_context_high->metal_4h` score `-0.8131` n `109` status `ready` deltaP `2.7453` edge `0.0032` maxDD `-1.7265`
- `market_context_high->metal_1h` score `-0.912` n `111` status `ready` deltaP `0.4505` edge `-0.0037` maxDD `-0.6911`
- `market_context_high->commodity_4h` score `-1.0047` n `109` status `ready` deltaP `5.0739` edge `-0.0166` maxDD `-0.4094`
- `market_context_high->index_1h` score `-1.2015` n `111` status `ready` deltaP `-6.4574` edge `-0.0062` maxDD `-0.4036`
- `market_context_high->fx_4h` score `-1.2079` n `109` status `ready` deltaP `3.9788` edge `0.0001` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3341` n `109` status `ready` deltaP `-9.3142` edge `-0.0052` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.9356` n `111` status `ready` deltaP `-4.5059` edge `-0.0749` maxDD `-7.4567`
- `market_context_high->commodity_24h` score `-2.4823` n `103` status `ready` deltaP `-6.4017` edge `-0.1757` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0179` n `109` status `ready` deltaP `-13.7489` edge `-0.0984` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.4195` n `111` status `ready` deltaP `-13.202` edge `-0.0691` maxDD `-4.8945`
- `market_context_high->fx_24h` score `-3.6222` n `103` status `ready` deltaP `1.4832` edge `-0.0092` maxDD `-5.5361`
- `market_context_high->crypto_major_1h` score `-3.6488` n `111` status `ready` deltaP `-7.5053` edge `-0.0884` maxDD `-8.2508`
- `market_context_high->crypto_alt_4h` score `-3.9509` n `109` status `ready` deltaP `-2.5985` edge `-0.1815` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3628` n `103` status `ready` deltaP `-20.4828` edge `-0.0749` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9428` n `109` status `ready` deltaP `1.2321` edge `-0.1616` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.5969` n `103` status `ready` deltaP `-25.0607` edge `-0.8479` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.3833` n `103` status `ready` deltaP `-20.2754` edge `-1.2488` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
