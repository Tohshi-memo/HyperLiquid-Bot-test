# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T10:07:33.587483+00:00`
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
- `market_context_high->commodity_1h` score `-0.1993` n `103` status `ready` deltaP `1.9054` edge `0.0077` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6377` n `103` status `ready` deltaP `-0.4128` edge `-0.0037` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.7177` n `103` status `ready` deltaP `5.3961` edge `-0.0007` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-0.956` n `100` status `ready` deltaP `6.0138` edge `-0.0628` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.2112` n `100` status `ready` deltaP `-1.095` edge `-0.0025` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.367` n `103` status `ready` deltaP `-5.476` edge `-0.013` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5684` n `103` status `ready` deltaP `-13.1304` edge `-0.0098` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5989` n `103` status `ready` deltaP `-11.3191` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.5991` n `103` status `ready` deltaP `-2.3502` edge `-0.0595` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7339` n `103` status `ready` deltaP `-4.2963` edge `-0.0686` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4988` n `103` status `ready` deltaP `-15.7331` edge `-0.0749` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.8136` n `100` status `ready` deltaP `-15.658` edge `-0.0613` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.8983` n `103` status `ready` deltaP `-19.3005` edge `-0.1664` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0994` n `103` status `ready` deltaP `-5.9496` edge `-0.1782` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.6803` n `100` status `ready` deltaP `-8.7962` edge `-0.0449` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-6.0897` n `103` status `ready` deltaP `-0.4691` edge `-0.1625` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.8608` n `100` status `ready` deltaP `-27.2573` edge `-0.9999` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-21.5082` n `100` status `ready` deltaP `-23.8411` edge `-1.3496` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
