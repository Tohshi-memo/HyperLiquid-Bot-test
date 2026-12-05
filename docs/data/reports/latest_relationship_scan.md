# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T13:37:28.387060+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3921`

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

- `market_context_high->unknown_4h` score `719.2479` n `60` status `ready` deltaP `2.1443` edge `59.9297` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `57.2991` n `60` status `ready` deltaP `62.6736` edge `4.3571` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `48.1889` n `60` status `ready` deltaP `58.2986` edge `3.6436` maxDD `-0.6548`
- `market_context_high->equity_24h` score `23.8208` n `60` status `ready` deltaP `31.9444` edge `1.7721` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.4518` n `60` status `ready` deltaP `50.376` edge `1.5938` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `17.0494` n `60` status `ready` deltaP `41.0976` edge `1.2263` maxDD `-5.0268`
- `market_context_high->commodity_24h` score `8.4598` n `60` status `ready` deltaP `40.0694` edge `0.5302` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.0674` n `60` status `ready` deltaP `33.5874` edge `0.3929` maxDD `-1.229`
- `market_context_high->index_24h` score `5.1376` n `60` status `ready` deltaP `32.4653` edge `0.2117` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `3.1211` n `60` status `ready` deltaP `11.1377` edge `0.3102` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.9298` n `60` status `ready` deltaP `20.5488` edge `0.0515` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.628` n `60` status `ready` deltaP `8.8722` edge `0.2493` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `0.9029` n `60` status `ready` deltaP `9.8984` edge `0.0855` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3895` n `60` status `ready` deltaP `11.4571` edge `0.0019` maxDD `-0.2674`
- `market_context_high->index_1h` score `0.0271` n `60` status `ready` deltaP `6.2575` edge `0.0056` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.2493` n `60` status `ready` deltaP `4.4611` edge `0.0334` maxDD `-3.0464`
- `market_context_high->commodity_1h` score `-0.2565` n `60` status `ready` deltaP `3.1437` edge `0.0023` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.2762` n `60` status `ready` deltaP `8.2216` edge `-0.0073` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.6054` n `60` status `ready` deltaP `12.0139` edge `0.022` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.8053` n `60` status `ready` deltaP `-16.6972` edge `-0.0436` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
