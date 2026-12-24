# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T00:22:48.283016+00:00`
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

- `market_context_high->metal_24h` score `-0.0647` n `110` status `ready` deltaP `6.7803` edge `0.0543` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4753` n `141` status `ready` deltaP `2.9239` edge `0.0012` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7383` n `141` status `ready` deltaP `-2.2221` edge `-0.005` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-0.9684` n `135` status `ready` deltaP `1.1992` edge `0.0018` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.0758` n `135` status `ready` deltaP `6.0772` edge `-0.0094` maxDD `-1.9944`
- `market_context_high->fx_4h` score `-1.5642` n `135` status `ready` deltaP `0.2394` edge `0.0007` maxDD `-0.9452`
- `market_context_high->index_4h` score `-1.7693` n `135` status `ready` deltaP `-6.3369` edge `0.0025` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.9074` n `141` status `ready` deltaP `-5.4614` edge `-0.0155` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.1099` n `110` status `ready` deltaP `-13.5733` edge `-0.0279` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.8271` n `110` status `ready` deltaP `0.5524` edge `-0.0835` maxDD `-6.7951`
- `market_context_high->crypto_major_4h` score `-3.2317` n `135` status `ready` deltaP `4.2502` edge `-0.1353` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.6878` n `141` status `ready` deltaP `-8.2027` edge `-0.0562` maxDD `-10.3815`
- `market_context_high->equity_4h` score `-3.9975` n `135` status `ready` deltaP `-9.5619` edge `-0.0113` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.1091` n `110` status `ready` deltaP `-3.7816` edge `-0.021` maxDD `-5.0304`
- `market_context_high->crypto_alt_1h` score `-4.9514` n `141` status `ready` deltaP `-6.8161` edge `-0.1004` maxDD `-14.6755`
- `market_context_high->crypto_alt_4h` score `-5.8657` n `135` status `ready` deltaP `1.1111` edge `-0.1448` maxDD `-22.1134`
- `market_context_high->crypto_major_1h` score `-6.1294` n `141` status `ready` deltaP `-8.6837` edge `-0.13` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-7.198` n `110` status `ready` deltaP `-14.2992` edge `-0.2963` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-35.4036` n `110` status `ready` deltaP `-24.577` edge `-1.378` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
