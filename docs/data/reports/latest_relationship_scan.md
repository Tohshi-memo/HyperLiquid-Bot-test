# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T01:22:30.839265+00:00`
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

- `market_context_high->metal_24h` score `0.1112` n `114` status `ready` deltaP `8.6623` edge `0.0643` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4558` n `141` status `ready` deltaP `3.2233` edge `0.0017` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7282` n `141` status `ready` deltaP `-2.0724` edge `-0.0047` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0165` n `139` status `ready` deltaP `0.2742` edge `0.0018` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1775` n `139` status `ready` deltaP `5.1523` edge `-0.0095` maxDD `-2.1711`
- `market_context_high->fx_4h` score `-1.6926` n `139` status `ready` deltaP `-1.0364` edge `0.0` maxDD `-1.0648`
- `market_context_high->index_4h` score `-1.8153` n `139` status `ready` deltaP `-6.7621` edge `0.0015` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.893` n `141` status `ready` deltaP `-5.3117` edge `-0.0153` maxDD `-2.2299`
- `market_context_high->index_24h` score `-1.987` n `114` status `ready` deltaP `-11.6594` edge `-0.0249` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-3.0626` n `139` status `ready` deltaP `4.8769` edge `-0.1178` maxDD `-17.9215`
- `market_context_high->commodity_24h` score `-3.5892` n `114` status `ready` deltaP `-0.667` edge `-0.1019` maxDD `-9.7538`
- `market_context_high->equity_1h` score `-3.6351` n `141` status `ready` deltaP `-7.9033` edge `-0.0538` maxDD `-10.3815`
- `market_context_high->equity_4h` score `-4.033` n `139` status `ready` deltaP `-9.7068` edge `-0.0133` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.2717` n `114` status `ready` deltaP `-5.0256` edge `-0.0225` maxDD `-5.3308`
- `market_context_high->crypto_alt_1h` score `-4.8843` n `141` status `ready` deltaP `-6.367` edge `-0.0978` maxDD `-14.6755`
- `market_context_high->crypto_alt_4h` score `-5.6269` n `139` status `ready` deltaP `1.951` edge `-0.1305` maxDD `-22.1134`
- `market_context_high->crypto_major_1h` score `-6.0358` n `141` status `ready` deltaP `-8.3843` edge `-0.1242` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.715` n `114` status `ready` deltaP `-12.2258` edge `-0.2482` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.8297` n `114` status `ready` deltaP `-23.9127` edge `-1.3346` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
