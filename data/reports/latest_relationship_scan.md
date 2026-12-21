# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T03:08:19.222982+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9226`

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

- `market_context_high->commodity_24h` score `0.1066` n `73` status `ready` deltaP `15.4943` edge `-0.009` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0831` n `103` status `ready` deltaP `12.8208` edge `0.0224` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2678` n `103` status `ready` deltaP `0.8575` edge `0.0059` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5949` n `103` status `ready` deltaP `0.186` edge `-0.0022` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7302` n `103` status `ready` deltaP `-2.0551` edge `-0.0041` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8961` n `103` status `ready` deltaP `2.4294` edge `-0.0038` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.3315` n `73` status `ready` deltaP `-5.5836` edge `0.0174` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3795` n `103` status `ready` deltaP `-5.8519` edge `-0.0121` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4204` n `103` status `ready` deltaP `-10.7638` edge `-0.0066` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.4827` n `103` status `ready` deltaP `-9.9718` edge `-0.0062` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6287` n `103` status `ready` deltaP `-2.6496` edge `-0.0613` maxDD `-6.388`
- `market_context_high->fx_24h` score `-2.041` n `73` status `ready` deltaP `-1.4266` edge `-0.0284` maxDD `-1.9072`
- `market_context_high->crypto_major_1h` score `-2.6656` n `103` status `ready` deltaP `-3.5478` edge `-0.0679` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2519` n `103` status `ready` deltaP `-13.787` edge `-0.0673` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.2581` n `73` status `ready` deltaP `-30.7947` edge `-0.0603` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.5217` n `103` status `ready` deltaP `-17.0826` edge `-0.1329` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0364` n `103` status `ready` deltaP `-5.2637` edge `-0.1747` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-6.0437` n `103` status `ready` deltaP `-0.3886` edge `-0.1592` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-13.7609` n `73` status `ready` deltaP `-14.9644` edge `-0.9546` maxDD `-48.1214`
- `market_context_high->equity_24h` score `-15.1295` n `73` status `ready` deltaP `-43.8735` edge `-1.0904` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
