# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T19:22:31.969503+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9089`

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

- `market_context_high->commodity_1h` score `-0.285` n `106` status `ready` deltaP `0.7937` edge `0.0044` maxDD `-0.3648`
- `market_context_high->commodity_4h` score `-0.3476` n `103` status `ready` deltaP `9.0871` edge `0.0114` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5251` n `106` status `ready` deltaP `1.7371` edge `-0.0036` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6352` n `106` status `ready` deltaP `-0.8982` edge `-0.0039` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.7511` n `100` status `ready` deltaP `2.6159` edge `0.0111` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.8964` n `103` status `ready` deltaP `2.4997` edge `-0.0043` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3641` n `103` status `ready` deltaP `-4.8662` edge `-0.0167` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.4193` n `106` status `ready` deltaP `-9.1939` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->commodity_24h` score `-1.4896` n `100` status `ready` deltaP `0.7336` edge `-0.096` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.501` n `106` status `ready` deltaP `-1.1835` edge `-0.0547` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5859` n `103` status `ready` deltaP `-13.5878` edge `-0.009` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.7681` n `106` status `ready` deltaP `-4.2679` edge `-0.0672` maxDD `-7.4685`
- `market_context_high->equity_1h` score `-3.3001` n `106` status `ready` deltaP `-14.3289` edge `-0.0692` maxDD `-3.4892`
- `market_context_high->equity_4h` score `-3.6828` n `103` status `ready` deltaP `-18.6908` edge `-0.1507` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9868` n `100` status `ready` deltaP `-2.4671` edge `-0.0293` maxDD `-5.252`
- `market_context_high->crypto_alt_4h` score `-3.9907` n `103` status `ready` deltaP `-4.73` edge `-0.1724` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.2988` n `100` status `ready` deltaP `-19.3979` edge `-0.0768` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.807` n `103` status `ready` deltaP `1.0552` edge `-0.1491` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.593` n `100` status `ready` deltaP `-31.7024` edge `-1.0533` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.5983` n `100` status `ready` deltaP `-23.9239` edge `-1.3606` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
