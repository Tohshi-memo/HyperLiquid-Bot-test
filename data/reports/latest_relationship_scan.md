# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T05:07:26.074772+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9132`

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

- `market_context_high->commodity_24h` score `0.2293` n `81` status `ready` deltaP `17.495` edge `-0.0169` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0309` n `103` status `ready` deltaP `12.2883` edge `0.0216` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2483` n `103` status `ready` deltaP `1.1569` edge `0.0064` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.626` n `103` status `ready` deltaP `-0.8575` edge `-0.0034` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6517` n `103` status `ready` deltaP `-0.7122` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.8443` n `103` status `ready` deltaP `3.2619` edge `-0.0027` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0511` n `81` status `ready` deltaP `-1.6887` edge `0.0148` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3806` n `103` status `ready` deltaP `-5.9333` edge `-0.0117` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4538` n `103` status `ready` deltaP `-11.3012` edge `-0.0073` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5486` n `103` status `ready` deltaP `-10.7203` edge `-0.0067` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6669` n `103` status `ready` deltaP `-3.0987` edge `-0.0632` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7123` n `103` status `ready` deltaP `-3.8472` edge `-0.0698` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-2.8907` n `81` status `ready` deltaP `-4.5097` edge `-0.0343` maxDD `-2.7889`
- `market_context_high->index_24h` score `-2.9602` n `81` status `ready` deltaP `-24.8705` edge `-0.0616` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-3.4065` n `103` status `ready` deltaP `-14.8349` edge `-0.0732` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.6074` n `103` status `ready` deltaP `-17.4713` edge `-0.1413` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.998` n `103` status `ready` deltaP `-5.0349` edge `-0.1713` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-5.869` n `103` status `ready` deltaP `0.4455` edge `-0.1502` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.6529` n `81` status `ready` deltaP `-37.408` edge `-1.0724` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-15.744` n `81` status `ready` deltaP `-18.2115` edge `-1.0546` maxDD `-56.063`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
