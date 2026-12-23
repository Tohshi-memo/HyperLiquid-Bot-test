# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T21:37:46.268403+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10129`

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

- `market_context_high->metal_24h` score `-0.2076` n `108` status `ready` deltaP `5.7871` edge `0.0426` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.2325` n `136` status `ready` deltaP `3.7029` edge `-0.0013` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.5567` n `136` status `ready` deltaP `1.5675` edge `-0.0002` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7387` n `124` status `ready` deltaP `5.2075` edge `-0.0122` maxDD `-1.7114`
- `market_context_high->fx_4h` score `-0.837` n `124` status `ready` deltaP `3.334` edge `0.0018` maxDD `-0.8401`
- `market_context_high->index_1h` score `-0.8436` n `136` status `ready` deltaP `-4.1256` edge `-0.0058` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.2874` n `124` status `ready` deltaP `-2.9406` edge `-0.0115` maxDD `-2.3824`
- `market_context_high->commodity_1h` score `-1.9632` n `136` status `ready` deltaP `-6.2786` edge `-0.0147` maxDD `-2.2299`
- `market_context_high->index_4h` score `-2.1338` n `124` status `ready` deltaP `-9.9774` edge `-0.0036` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.21` n `108` status `ready` deltaP `-14.5834` edge `-0.034` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.7442` n `108` status `ready` deltaP `-0.3472` edge `-0.0899` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.6408` n `124` status `ready` deltaP `2.5325` edge `-0.1763` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.8724` n `136` status `ready` deltaP `-9.6249` edge `-0.0621` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0076` n `108` status `ready` deltaP `-3.125` edge `-0.0187` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-5.0436` n `124` status `ready` deltaP `-14.3588` edge `-0.0665` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-5.2352` n `136` status `ready` deltaP `-8.5637` edge `-0.1124` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.421` n `136` status `ready` deltaP `-10.3337` edge `-0.1433` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.6768` n `124` status `ready` deltaP `-1.9178` edge `-0.1922` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.7736` n `108` status `ready` deltaP `-15.3935` edge `-0.3628` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-37.0806` n `108` status `ready` deltaP `-26.0995` edge `-1.5076` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
