# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T10:22:53.556586+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8926`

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

- `market_context_high->commodity_4h` score `0.1034` n `103` status `ready` deltaP `12.7457` edge `0.0246` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1899` n `103` status `ready` deltaP `2.0551` edge `0.0079` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6478` n `103` status `ready` deltaP `-0.5625` edge `-0.004` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.7264` n `103` status `ready` deltaP `5.2436` edge `-0.0008` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-0.9599` n `100` status `ready` deltaP `6.0138` edge `-0.0633` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.2112` n `100` status `ready` deltaP `-1.095` edge `-0.0025` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3567` n `103` status `ready` deltaP `-5.3235` edge `-0.0127` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5771` n `103` status `ready` deltaP `-13.2829` edge `-0.0099` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.596` n `103` status `ready` deltaP `-2.3502` edge `-0.0591` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.6132` n `103` status `ready` deltaP `-11.4688` edge `-0.0071` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.7327` n `103` status `ready` deltaP `-4.2963` edge `-0.0685` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.524` n `103` status `ready` deltaP `-15.8828` edge `-0.076` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.8334` n `100` status `ready` deltaP `-15.8307` edge `-0.0618` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9179` n `103` status `ready` deltaP `-19.453` edge `-0.1679` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0861` n `103` status `ready` deltaP `-5.9496` edge `-0.1765` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.6629` n `100` status `ready` deltaP `-8.6235` edge `-0.0446` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-6.0693` n `103` status `ready` deltaP `-0.4691` edge `-0.1608` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.9394` n `100` status `ready` deltaP `-27.4301` edge `-1.0053` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-21.5324` n `100` status `ready` deltaP `-23.8411` edge `-1.3527` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
