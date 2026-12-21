# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T12:07:29.492387+00:00`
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

- `market_context_high->commodity_4h` score `-0.0275` n `103` status `ready` deltaP `11.6786` edge `0.0208` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2172` n `103` status `ready` deltaP `1.7557` edge `0.0064` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6361` n `103` status `ready` deltaP `-0.4128` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6511` n `103` status `ready` deltaP `-1.1569` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7897` n `103` status `ready` deltaP `4.1766` edge `-0.0018` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-1.0641` n `100` status `ready` deltaP `5.1503` edge `-0.0709` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.1115` n `100` status `ready` deltaP `-0.0587` edge `-0.0011` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.2802` n `103` status `ready` deltaP `-4.2565` edge `-0.01` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5695` n `103` status `ready` deltaP `-2.0508` edge `-0.0577` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5978` n `103` status `ready` deltaP `-13.7402` edge `-0.0095` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6132` n `103` status `ready` deltaP `-11.4688` edge `-0.0071` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6811` n `103` status `ready` deltaP `-3.8472` edge `-0.0672` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.3385` n `103` status `ready` deltaP `-13.7913` edge `-0.0744` maxDD `-3.616`
- `market_context_high->equity_4h` score `-3.8264` n `103` status `ready` deltaP `-18.9957` edge `-0.1601` maxDD `-8.306`
- `market_context_high->crypto_alt_4h` score `-3.9412` n `103` status `ready` deltaP `-5.1874` edge `-0.163` maxDD `-18.6158`
- `market_context_high->index_24h` score `-3.9757` n `100` status `ready` deltaP `-17.0397` edge `-0.0656` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.5434` n `100` status `ready` deltaP `-7.4145` edge `-0.0427` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.7572` n `103` status `ready` deltaP `0.5979` edge `-0.1419` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.3017` n `100` status `ready` deltaP `-28.639` edge `-1.0288` maxDD `-25.0998`
- `market_context_high->crypto_major_24h` score `-21.6283` n `100` status `ready` deltaP `-23.8411` edge `-1.365` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
