# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T00:37:34.251851+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10863`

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

- `market_context_high->metal_24h` score `-0.0185` n `111` status `ready` deltaP `7.2635` edge `0.057` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4667` n `141` status `ready` deltaP `3.0736` edge `0.0013` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7383` n `141` status `ready` deltaP `-2.2221` edge `-0.005` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-0.9793` n `136` status `ready` deltaP `0.9595` edge `0.002` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.0986` n `136` status `ready` deltaP `5.8375` edge `-0.0097` maxDD `-1.9944`
- `market_context_high->fx_4h` score `-1.6075` n `136` status `ready` deltaP `-0.1255` edge `0.0003` maxDD `-1.0072`
- `market_context_high->index_4h` score `-1.7389` n `136` status `ready` deltaP `-5.972` edge `0.0026` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.9074` n `141` status `ready` deltaP `-5.4614` edge `-0.0155` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.0781` n `111` status `ready` deltaP `-13.0819` edge `-0.0271` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-3.0255` n `111` status `ready` deltaP `0.2347` edge `-0.0884` maxDD `-7.5562`
- `market_context_high->crypto_major_4h` score `-3.187` n `136` status `ready` deltaP `4.5552` edge `-0.1316` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.6878` n `141` status `ready` deltaP `-8.2027` edge `-0.0562` maxDD `-10.3815`
- `market_context_high->equity_4h` score `-3.9452` n `136` status `ready` deltaP `-9.1643` edge `-0.0096` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.1633` n `111` status `ready` deltaP `-4.101` edge `-0.0218` maxDD `-5.1576`
- `market_context_high->crypto_alt_1h` score `-4.9298` n `141` status `ready` deltaP `-6.6664` edge `-0.0996` maxDD `-14.6755`
- `market_context_high->crypto_alt_4h` score `-5.7902` n `136` status `ready` deltaP `1.4706` edge `-0.1409` maxDD `-22.1134`
- `market_context_high->crypto_major_1h` score `-6.1162` n `141` status `ready` deltaP `-8.6837` edge `-0.1289` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-7.0705` n `111` status `ready` deltaP `-13.7669` edge `-0.2835` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-35.2704` n `111` status `ready` deltaP `-24.5918` edge `-1.3668` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
