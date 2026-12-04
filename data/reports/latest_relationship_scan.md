# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T23:52:30.933415+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6078`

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

- `market_context_high->unknown_4h` score `305.1903` n `115` status `ready` deltaP `1.9194` edge `25.4264` maxDD `-0.2004`
- `market_context_high->equity_24h` score `6.7695` n `115` status `ready` deltaP `14.7404` edge `0.4855` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `6.7231` n `115` status `ready` deltaP `16.2394` edge `1.7552` maxDD `-62.4558`
- `market_context_high->commodity_24h` score `5.4371` n `115` status `ready` deltaP `40.086` edge `0.2782` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.9297` n `115` status `ready` deltaP `18.1972` edge `0.7314` maxDD `-24.836`
- `market_context_high->index_24h` score `1.5184` n `115` status `ready` deltaP `15.2612` edge `0.0733` maxDD `-0.2143`
- `market_context_high->fx_1h` score `0.4188` n `115` status `ready` deltaP `11.9747` edge `0.0022` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `-0.1771` n `115` status `ready` deltaP `2.8235` edge `0.1573` maxDD `-13.2394`
- `market_context_high->fx_24h` score `-0.1801` n `115` status `ready` deltaP `16.5911` edge `0.046` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1848` n `115` status `ready` deltaP `6.8995` edge `0.0013` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2479` n `115` status `ready` deltaP `3.4288` edge `0.0015` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5761` n `115` status `ready` deltaP `-3.4288` edge `0.0002` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.7831` n `115` status `ready` deltaP `-1.0684` edge `0.0413` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-0.8079` n `115` status `ready` deltaP `0.012` edge `0.0995` maxDD `-6.9193`
- `market_context_high->equity_1h` score `-0.8318` n `115` status `ready` deltaP `-1.4762` edge `-0.004` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.9086` n `115` status `ready` deltaP `-6.1299` edge `-0.0129` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.427` n `115` status `ready` deltaP `-2.0945` edge `0.0865` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.7684` n `115` status `ready` deltaP `-9.9033` edge `0.0141` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.8012` n `115` status `ready` deltaP `-15.3804` edge `-0.0377` maxDD `-2.1226`
- `market_context_high->crypto_alt_4h` score `-3.2391` n `115` status `ready` deltaP `5.5382` edge `0.3366` maxDD `-51.7699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
