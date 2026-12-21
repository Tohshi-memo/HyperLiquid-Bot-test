# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T06:52:24.998155+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9166`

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

- `market_context_high->commodity_4h` score `0.0175` n `103` status `ready` deltaP `12.1359` edge `0.0215` maxDD `-0.4094`
- `market_context_high->commodity_24h` score `-0.1287` n `88` status `ready` deltaP `13.9229` edge `-0.0287` maxDD `-1.45`
- `market_context_high->commodity_1h` score `-0.1985` n `103` status `ready` deltaP `1.9054` edge `0.0078` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6315` n `103` status `ready` deltaP `-0.4128` edge `-0.0029` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6751` n `103` status `ready` deltaP `-1.4563` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7976` n `103` status `ready` deltaP `4.0241` edge `-0.0018` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.8726` n `88` status `ready` deltaP `0.9322` edge `0.0122` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3915` n `103` status `ready` deltaP `-5.9333` edge `-0.0131` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4703` n `103` status `ready` deltaP `-11.4536` edge `-0.0084` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5749` n `103` status `ready` deltaP `-11.0197` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6186` n `103` status `ready` deltaP `-2.4999` edge `-0.061` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.6943` n `103` status `ready` deltaP `-3.8472` edge `-0.0683` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4676` n `103` status `ready` deltaP `-15.4337` edge `-0.0743` maxDD `-3.609`
- `market_context_high->fx_24h` score `-3.5707` n `88` status `ready` deltaP `-6.5415` edge `-0.0383` maxDD `-3.585`
- `market_context_high->equity_4h` score `-3.6869` n `103` status `ready` deltaP `-17.4713` edge `-0.1515` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.097` n `103` status `ready` deltaP `-5.9496` edge `-0.1779` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.2206` n `88` status `ready` deltaP `-20.7764` edge `-0.0611` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9256` n `103` status `ready` deltaP `0.2931` edge `-0.1539` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-17.4045` n `88` status `ready` deltaP `-20.5684` edge `-1.1367` maxDD `-62.9353`
- `market_context_high->equity_24h` score `-21.8479` n `88` status `ready` deltaP `-32.9212` edge `-1.0444` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
