# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T04:07:32.431644+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9178`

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

- `market_context_high->commodity_24h` score `0.125` n `77` status `ready` deltaP `16.5826` edge `-0.0139` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0855` n `103` status `ready` deltaP `12.8208` edge `0.0226` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2476` n `103` status `ready` deltaP `1.1569` edge `0.0065` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6143` n `103` status `ready` deltaP `-0.1134` edge `-0.0027` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6799` n `103` status `ready` deltaP `-1.4563` edge `-0.0039` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8598` n `103` status `ready` deltaP `3.0382` edge `-0.0032` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.2127` n `77` status `ready` deltaP `-3.4991` edge `0.0134` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3787` n `103` status `ready` deltaP `-5.8519` edge `-0.012` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4465` n `103` status `ready` deltaP `-11.2204` edge `-0.0069` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.509` n `103` status `ready` deltaP `-10.2712` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6661` n `103` status `ready` deltaP `-3.0987` edge `-0.0631` maxDD `-6.388`
- `market_context_high->fx_24h` score `-2.4694` n `77` status `ready` deltaP `-3.0842` edge `-0.0313` maxDD `-2.3137`
- `market_context_high->crypto_major_1h` score `-2.6824` n `103` status `ready` deltaP `-3.5478` edge `-0.0693` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.1028` n `77` status `ready` deltaP `-27.6429` edge `-0.0614` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-3.3346` n `103` status `ready` deltaP `-14.2361` edge `-0.0712` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.5828` n `103` status `ready` deltaP `-17.5392` edge `-0.1377` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.9956` n `103` status `ready` deltaP `-4.9593` edge `-0.1715` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-5.9581` n `103` status `ready` deltaP `-0.0842` edge `-0.1541` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-14.7208` n `77` status `ready` deltaP `-16.6723` edge `-1.0033` maxDD `-51.8265`
- `market_context_high->equity_24h` score `-14.9102` n `77` status `ready` deltaP `-40.437` edge `-1.0852` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
