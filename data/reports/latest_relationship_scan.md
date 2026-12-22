# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T08:37:56.143233+00:00`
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

- `market_context_high->metal_24h` score `0.2304` n `103` status `ready` deltaP `8.33` edge `0.0548` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4305` n `109` status `ready` deltaP `1.5258` edge `-0.003` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.4555` n `109` status `ready` deltaP `-1.806` edge `0.0001` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4748` n `109` status `ready` deltaP `8.4275` edge `0.0052` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.4995` n `109` status `ready` deltaP `1.6755` edge `0.0001` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7802` n `109` status `ready` deltaP `-6.5621` edge `-0.0054` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.9284` n `109` status `ready` deltaP `1.0685` edge `-0.0004` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2981` n `109` status `ready` deltaP `2.9118` edge `-0.0003` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4053` n `109` status `ready` deltaP `-10.5337` edge `-0.0062` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8815` n `109` status `ready` deltaP `-4.4278` edge `-0.0768` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.1333` n `103` status `ready` deltaP `-5.36` edge `-0.1379` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.1613` n `109` status `ready` deltaP `-13.2066` edge `-0.0627` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.3452` n `109` status `ready` deltaP `-16.1879` edge `-0.1241` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.5593` n `109` status `ready` deltaP `-7.61` edge `-0.0925` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5757` n `103` status `ready` deltaP `2.0041` edge `-0.0088` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0638` n `109` status `ready` deltaP `-3.3607` edge `-0.1909` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5393` n `103` status `ready` deltaP `-20.83` edge `-0.0873` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.2538` n `109` status `ready` deltaP `0.165` edge `-0.1804` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.2553` n `103` status `ready` deltaP `-30.6163` edge `-1.0324` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.2795` n `103` status `ready` deltaP `-21.1434` edge `-1.2297` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
