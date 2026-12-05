# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T09:22:32.465759+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6684`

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

- `market_context_high->unknown_4h` score `502.0629` n `77` status `ready` deltaP `2.5123` edge `41.8285` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `40.0453` n `77` status `ready` deltaP `42.8459` edge `3.3338` maxDD `-17.5868`
- `market_context_high->crypto_major_4h` score `17.4424` n `77` status `ready` deltaP `40.1964` edge `1.2558` maxDD `-4.286`
- `market_context_high->equity_24h` score `16.7213` n `77` status `ready` deltaP `24.4927` edge `1.2498` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `15.9523` n `77` status `ready` deltaP `36.9566` edge `2.3968` maxDD `-41.5077`
- `market_context_high->commodity_24h` score `7.3649` n `77` status `ready` deltaP `41.5337` edge `0.4292` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `5.2786` n `77` status `ready` deltaP `22.3314` edge `0.8362` maxDD `-17.6662`
- `market_context_high->index_24h` score `4.2847` n `77` status `ready` deltaP `29.5139` edge `0.1603` maxDD `0.0`
- `market_context_high->equity_4h` score `2.7786` n `77` status `ready` deltaP `14.4956` edge `0.2376` maxDD `-2.8816`
- `market_context_high->crypto_major_1h` score `1.0903` n `77` status `ready` deltaP `8.4863` edge `0.2142` maxDD `-7.8124`
- `market_context_high->fx_1h` score `0.735` n `77` status `ready` deltaP `13.1834` edge `0.0017` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.4431` n `77` status `ready` deltaP `7.0458` edge `0.0662` maxDD `-1.0997`
- `market_context_high->index_4h` score `0.2397` n `77` status `ready` deltaP `4.3376` edge `0.0354` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.2107` n `77` status `ready` deltaP `-0.3053` edge `0.1584` maxDD `-7.6812`
- `market_context_high->fx_4h` score `-0.0669` n `77` status `ready` deltaP `9.7284` edge `-0.0029` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.0824` n `77` status `ready` deltaP `6.4916` edge `0.0023` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.3081` n `77` status `ready` deltaP `0.5036` edge `0.0022` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.5247` n `77` status `ready` deltaP `15.4762` edge `0.0328` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7885` n `77` status `ready` deltaP `-2.5915` edge `0.0001` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.7828` n `77` status `ready` deltaP `-10.238` edge `-0.0178` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
