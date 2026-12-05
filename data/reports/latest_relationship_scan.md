# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T11:52:31.689732+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3937`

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

- `market_context_high->unknown_4h` score `605.2342` n `67` status `ready` deltaP `2.3185` edge `50.4274` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `50.7241` n `67` status `ready` deltaP `54.8637` edge `3.9268` maxDD `-3.5775`
- `market_context_high->crypto_alt_24h` score `38.9455` n `67` status `ready` deltaP `48.1991` edge `3.1168` maxDD `-12.4133`
- `market_context_high->equity_24h` score `21.2083` n `67` status `ready` deltaP `30.7292` edge `1.5625` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.9951` n `67` status `ready` deltaP `45.1675` edge `1.4238` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `12.4361` n `67` status `ready` deltaP `32.217` edge `1.0102` maxDD `-11.4243`
- `market_context_high->commodity_24h` score `7.9657` n `67` status `ready` deltaP `40.9438` edge `0.4832` maxDD `-3.3879`
- `market_context_high->equity_4h` score `5.3849` n `67` status `ready` deltaP `25.3504` edge `0.3201` maxDD `-1.229`
- `market_context_high->index_24h` score `4.804` n `67` status `ready` deltaP `31.25` edge `0.192` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.3953` n `67` status `ready` deltaP `8.0771` edge `0.2494` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.1211` n `67` status `ready` deltaP `12.1906` edge `0.044` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.8148` n `67` status `ready` deltaP `4.6429` edge `0.1891` maxDD `-6.914`
- `market_context_high->commodity_4h` score `0.3635` n `67` status `ready` deltaP `4.8053` edge `0.0745` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3578` n `67` status `ready` deltaP `10.908` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.0784` n `67` status `ready` deltaP `12.2042` edge `-0.0043` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.0323` n `67` status `ready` deltaP `7.3197` edge `0.0032` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.3802` n `67` status `ready` deltaP `1.4814` edge `0.0035` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.5921` n `67` status `ready` deltaP `-0.4647` edge `0.0111` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.8649` n `67` status `ready` deltaP `12.0646` edge `0.0272` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.9532` n `67` status `ready` deltaP `-19.362` edge `-0.0448` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
