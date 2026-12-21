# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T07:07:45.697443+00:00`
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

- `market_context_high->commodity_4h` score `0.0211` n `103` status `ready` deltaP `12.1359` edge `0.0218` maxDD `-0.4094`
- `market_context_high->commodity_24h` score `-0.1946` n `89` status `ready` deltaP `13.1823` edge `-0.0322` maxDD `-1.45`
- `market_context_high->commodity_1h` score `-0.1969` n `103` status `ready` deltaP `1.9054` edge `0.008` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6229` n `103` status `ready` deltaP `-0.2631` edge `-0.0028` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6751` n `103` status `ready` deltaP `-1.4563` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7881` n `103` status `ready` deltaP `4.1766` edge `-0.0016` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.8586` n `89` status `ready` deltaP `1.2575` edge `0.0112` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3947` n `103` status `ready` deltaP `-5.9333` edge `-0.0135` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4711` n `103` status `ready` deltaP `-11.4536` edge `-0.0085` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5749` n `103` status `ready` deltaP `-11.0197` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6178` n `103` status `ready` deltaP `-2.4999` edge `-0.0609` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7111` n `103` status `ready` deltaP `-3.9969` edge `-0.0687` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4628` n `103` status `ready` deltaP `-15.4337` edge `-0.0739` maxDD `-3.609`
- `market_context_high->fx_24h` score `-3.6672` n `89` status `ready` deltaP `-6.79` edge `-0.0389` maxDD `-3.7149`
- `market_context_high->equity_4h` score `-3.694` n `103` status `ready` deltaP `-17.4713` edge `-0.1524` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1041` n `103` status `ready` deltaP `-5.9496` edge `-0.1788` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1769` n `89` status `ready` deltaP `-20.2597` edge `-0.0609` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9594` n `103` status `ready` deltaP `0.1406` edge `-0.1557` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-17.6239` n `89` status `ready` deltaP `-20.8748` edge `-1.1481` maxDD `-63.7766`
- `market_context_high->equity_24h` score `-21.7413` n `89` status `ready` deltaP `-32.3533` edge `-1.0393` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
