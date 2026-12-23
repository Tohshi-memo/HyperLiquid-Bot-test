# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T11:37:48.700562+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->metal_24h` score `-0.2598` n `106` status `ready` deltaP `7.4882` edge `0.0279` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.3123` n `120` status `ready` deltaP `2.7794` edge `-0.0016` maxDD `-0.4364`
- `market_context_high->commodity_1h` score `-0.6964` n `120` status `ready` deltaP `-4.1018` edge `-0.0064` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.7816` n `120` status `ready` deltaP `3.5467` edge `-0.0121` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.8474` n `120` status `ready` deltaP `3.0996` edge `0.001` maxDD `-0.7573`
- `market_context_high->metal_1h` score `-1.3745` n `120` status `ready` deltaP `-3.6776` edge `-0.0084` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6658` n `120` status `ready` deltaP `-13.75` edge `-0.0142` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.8984` n `120` status `ready` deltaP `-11.4321` edge `-0.0114` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.5467` n `106` status `ready` deltaP `-2.4698` edge `-0.0959` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.6217` n `120` status `ready` deltaP `-6.6768` edge `-0.0315` maxDD `-3.0638`
- `market_context_high->index_24h` score `-3.6567` n `106` status `ready` deltaP `-15.6316` edge `-0.0484` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9387` n `106` status `ready` deltaP `-2.4436` edge `-0.016` maxDD `-5.0082`
- `market_context_high->equity_4h` score `-4.1853` n `120` status `ready` deltaP `-17.2256` edge `-0.1601` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.7646` n `120` status `ready` deltaP `-2.9878` edge `-0.2769` maxDD `-18.4557`
- `market_context_high->equity_1h` score `-5.0313` n `120` status `ready` deltaP `-17.1407` edge `-0.1096` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.4833` n `120` status `ready` deltaP `-10.7485` edge `-0.1377` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.7119` n `120` status `ready` deltaP `-12.4152` edge `-0.1676` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.8959` n `120` status `ready` deltaP `-6.9004` edge `-0.2606` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-14.1839` n `106` status `ready` deltaP `-17.1482` edge `-0.5329` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-39.8026` n `106` status `ready` deltaP `-28.279` edge `-1.7199` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
