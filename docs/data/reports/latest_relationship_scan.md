# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T03:52:35.156164+00:00`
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

- `market_context_high->commodity_24h` score `0.1172` n `76` status `ready` deltaP `16.3281` edge `-0.0132` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0867` n `103` status `ready` deltaP `12.8208` edge `0.0227` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2483` n `103` status `ready` deltaP `1.1569` edge `0.0064` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.605` n `103` status `ready` deltaP `0.0363` edge `-0.0025` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6931` n `103` status `ready` deltaP `-1.606` edge `-0.004` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8693` n `103` status `ready` deltaP `2.886` edge `-0.0034` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.2486` n `76` status `ready` deltaP `-3.9928` edge `0.0137` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3803` n `103` status `ready` deltaP `-5.8519` edge `-0.0122` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4465` n `103` status `ready` deltaP `-11.2204` edge `-0.0069` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5222` n `103` status `ready` deltaP `-10.4209` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6568` n `103` status `ready` deltaP `-2.949` edge `-0.0629` maxDD `-6.388`
- `market_context_high->fx_24h` score `-2.3638` n `76` status `ready` deltaP `-2.6929` edge `-0.0306` maxDD `-2.2075`
- `market_context_high->crypto_major_1h` score `-2.6824` n `103` status `ready` deltaP `-3.5478` edge `-0.0693` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.1395` n `76` status `ready` deltaP `-28.3928` edge `-0.0611` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-3.3322` n `103` status `ready` deltaP `-14.2361` edge `-0.071` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.5774` n `103` status `ready` deltaP `-17.5392` edge `-0.137` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0121` n `103` status `ready` deltaP `-5.1115` edge `-0.1726` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-5.9931` n `103` status `ready` deltaP `-0.2364` edge `-0.156` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-14.4473` n `76` status `ready` deltaP `-16.2622` edge `-0.9894` maxDD `-50.6858`
- `market_context_high->equity_24h` score `-14.966` n `76` status `ready` deltaP `-41.2554` edge `-1.0869` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
