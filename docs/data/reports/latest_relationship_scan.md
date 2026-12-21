# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T11:37:36.002633+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8938`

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

- `market_context_high->commodity_4h` score `0.0077` n `103` status `ready` deltaP `11.9835` edge `0.0217` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2063` n `103` status `ready` deltaP `1.9054` edge `0.0068` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6499` n `103` status `ready` deltaP `-1.1569` edge `-0.0034` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6548` n `103` status `ready` deltaP `-0.7122` edge `-0.0039` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.7707` n `103` status `ready` deltaP `4.4814` edge `-0.0014` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-1.0372` n `100` status `ready` deltaP `5.323` edge `-0.0686` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.1451` n `100` status `ready` deltaP `-0.4041` edge `-0.0016` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.2991` n `103` status `ready` deltaP `-4.5613` edge `-0.0104` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5672` n `103` status `ready` deltaP `-2.0508` edge `-0.0574` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.6001` n `103` status `ready` deltaP `-13.7402` edge `-0.0098` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6132` n `103` status `ready` deltaP `-11.4688` edge `-0.0071` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6596` n `103` status `ready` deltaP `-3.6975` edge `-0.0664` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.3589` n `103` status `ready` deltaP `-13.941` edge `-0.0751` maxDD `-3.616`
- `market_context_high->equity_4h` score `-3.8828` n `103` status `ready` deltaP `-19.3005` edge `-0.1653` maxDD `-8.306`
- `market_context_high->index_24h` score `-3.9349` n `100` status `ready` deltaP `-16.6943` edge `-0.0645` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-3.9882` n `103` status `ready` deltaP `-5.4922` edge `-0.167` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.577` n `100` status `ready` deltaP `-7.7599` edge `-0.0432` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.8404` n `103` status `ready` deltaP `0.2931` edge `-0.1468` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.1649` n `100` status `ready` deltaP `-28.2936` edge `-1.0197` maxDD `-25.0998`
- `market_context_high->crypto_major_24h` score `-21.6088` n `100` status `ready` deltaP `-23.8411` edge `-1.3625` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
