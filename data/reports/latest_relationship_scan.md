# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T02:07:28.281422+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9274`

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

- `market_context_high->commodity_24h` score `0.0619` n `69` status `ready` deltaP `14.1999` edge `-0.0061` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0269` n `102` status `ready` deltaP `12.4496` edge `0.0214` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2647` n `103` status `ready` deltaP `0.8575` edge `0.0063` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6252` n `103` status `ready` deltaP `-0.2631` edge `-0.0031` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7565` n `103` status `ready` deltaP `-2.3545` edge `-0.0043` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8999` n `102` status `ready` deltaP `2.3726` edge `-0.0039` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3943` n `102` status `ready` deltaP `-6.0614` edge `-0.0126` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4153` n `102` status `ready` deltaP `-10.7261` edge `-0.0062` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.4659` n `103` status `ready` deltaP `-9.8221` edge `-0.0058` maxDD `-0.4036`
- `market_context_high->metal_24h` score `-1.4688` n `69` status `ready` deltaP `-7.9897` edge `0.022` maxDD `-2.2908`
- `market_context_high->fx_24h` score `-1.6016` n `69` status `ready` deltaP `0.5031` edge `-0.0257` maxDD `-1.5564`
- `market_context_high->crypto_alt_1h` score `-1.6506` n `103` status `ready` deltaP `-2.6496` edge `-0.0641` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7267` n `103` status `ready` deltaP `-3.8472` edge `-0.071` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2027` n `103` status `ready` deltaP `-13.6373` edge `-0.0642` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.2893` n `69` status `ready` deltaP `-31.839` edge `-0.0574` maxDD `-1.497`
- `market_context_high->equity_4h` score `-3.5062` n `102` status `ready` deltaP `-17.2352` edge `-0.1299` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.997` n `102` status `ready` deltaP `-5.1303` edge `-0.1755` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.022` n `102` status `ready` deltaP `-0.0268` edge `-0.1598` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-12.7641` n `69` status `ready` deltaP `-13.0585` edge `-0.9051` maxDD `-44.2084`
- `market_context_high->equity_24h` score `-14.9675` n `69` status `ready` deltaP `-45.2354` edge `-1.0699` maxDD `-25.1287`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
