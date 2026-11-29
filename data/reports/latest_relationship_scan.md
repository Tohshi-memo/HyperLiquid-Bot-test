# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T10:22:29.869153+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9039`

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

- `market_context_high->equity_24h` score `1.6906` n `50` status `ready` deltaP `11.5069` edge `0.0833` maxDD `-0.1967`
- `market_context_high->fx_1h` score `0.5787` n `81` status `ready` deltaP `10.3441` edge `0.0014` maxDD `-0.1042`
- `market_context_high->metal_24h` score `0.4577` n `50` status `ready` deltaP `13.9375` edge `-0.0112` maxDD `-0.4863`
- `market_context_high->commodity_24h` score `0.2043` n `50` status `ready` deltaP `28.0139` edge `-0.0049` maxDD `-10.1198`
- `market_context_high->fx_24h` score `0.1453` n `50` status `ready` deltaP `9.1181` edge `-0.0018` maxDD `-0.8958`
- `market_context_high->fx_4h` score `0.1095` n `72` status `ready` deltaP `6.1822` edge `0.0075` maxDD `-0.1673`
- `market_context_high->index_24h` score `-0.0409` n `50` status `ready` deltaP `7.4236` edge `-0.0002` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-0.2493` n `81` status `ready` deltaP `1.6652` edge `-0.0008` maxDD `-0.3813`
- `market_context_high->commodity_1h` score `-0.426` n `81` status `ready` deltaP `-2.6373` edge `0.0059` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.4523` n `72` status `ready` deltaP `3.7094` edge `0.0098` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.7413` n `81` status `ready` deltaP `-5.7053` edge `-0.006` maxDD `-0.4139`
- `market_context_high->equity_1h` score `-1.016` n `81` status `ready` deltaP `-1.5912` edge `-0.0378` maxDD `-3.5483`
- `market_context_high->commodity_4h` score `-2.1331` n `72` status `ready` deltaP `-17.8015` edge `0.003` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.3715` n `81` status `ready` deltaP `-7.7253` edge `-0.0634` maxDD `-12.4646`
- `market_context_high->equity_4h` score `-3.5382` n `72` status `ready` deltaP `-16.1755` edge `-0.1421` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0675` n `72` status `ready` deltaP `-21.5785` edge `-0.0203` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.3236` n `81` status `ready` deltaP `-10.7914` edge `-0.1314` maxDD `-15.5566`
- `market_context_high->crypto_major_4h` score `-8.5627` n `72` status `ready` deltaP `-7.8083` edge `-0.211` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.3363` n `72` status `ready` deltaP `-27.8624` edge `-0.5828` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-21.87` n `50` status `ready` deltaP `-35.8264` edge `-0.7449` maxDD `-52.7671`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
