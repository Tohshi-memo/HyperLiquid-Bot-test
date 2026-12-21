# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T13:52:32.104289+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8950`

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

- `market_context_high->commodity_4h` score `-0.1573` n `103` status `ready` deltaP `10.6115` edge `0.0171` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2686` n `103` status `ready` deltaP `1.0072` edge `0.0048` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5692` n `103` status `ready` deltaP `0.6351` edge `-0.0019` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7266` n `103` status `ready` deltaP `-2.0551` edge `-0.0038` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8561` n `103` status `ready` deltaP `3.1095` edge `-0.0032` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0941` n `100` status `ready` deltaP `0.114` edge `-0.0008` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.1414` n `100` status `ready` deltaP `4.4594` edge `-0.0762` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3108` n `103` status `ready` deltaP `-4.5613` edge `-0.0119` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5368` n `103` status `ready` deltaP `-1.7514` edge `-0.0555` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5654` n `103` status `ready` deltaP `-13.2829` edge `-0.0084` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5737` n `103` status `ready` deltaP `-11.0197` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.5769` n `103` status `ready` deltaP `-3.0987` edge `-0.0635` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2326` n `103` status `ready` deltaP `-13.2696` edge `-0.0704` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.6069` n `103` status `ready` deltaP `-18.2335` edge `-0.1435` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8636` n `103` status `ready` deltaP `-4.73` edge `-0.1561` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.0946` n `100` status `ready` deltaP `-18.076` edge `-0.0686` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.419` n `100` status `ready` deltaP `-6.2055` edge `-0.0404` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6064` n `103` status `ready` deltaP `1.2077` edge `-0.1334` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.9236` n `100` status `ready` deltaP `-29.848` edge `-1.0083` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5613` n `100` status `ready` deltaP `-23.8411` edge `-1.3564` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
