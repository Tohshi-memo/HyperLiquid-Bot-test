# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T05:37:26.388949+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6626`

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

- `market_context_high->unknown_4h` score `543.1593` n `92` status `ready` deltaP `2.5715` edge `45.2528` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `18.8389` n `92` status `ready` deltaP `29.7177` edge `2.7156` maxDD `-29.8782`
- `market_context_high->equity_24h` score `13.2063` n `92` status `ready` deltaP `22.7355` edge `0.9686` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `8.1898` n `92` status `ready` deltaP `29.2616` edge `1.0788` maxDD `-11.5788`
- `market_context_high->commodity_24h` score `6.521` n `92` status `ready` deltaP `41.4704` edge `0.3593` maxDD `-3.3879`
- `market_context_high->crypto_alt_24h` score `5.6503` n `92` status `ready` deltaP `24.6754` edge `1.6537` maxDD `-76.1707`
- `market_context_high->index_24h` score `3.7176` n `92` status `ready` deltaP `26.9097` edge `0.1304` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.0498` n `92` status `ready` deltaP `15.3831` edge `0.7281` maxDD `-23.839`
- `market_context_high->fx_1h` score `0.6119` n `92` status `ready` deltaP `11.6897` edge `0.0014` maxDD `-0.2674`
- `market_context_high->equity_4h` score `0.4788` n `92` status `ready` deltaP `7.5755` edge `0.1807` maxDD `-4.2518`
- `market_context_high->crypto_major_1h` score `0.4608` n `92` status `ready` deltaP `4.7513` edge `0.1803` maxDD `-9.5656`
- `market_context_high->crypto_alt_1h` score `-0.1286` n `92` status `ready` deltaP `0.2538` edge `0.1394` maxDD `-8.9397`
- `market_context_high->commodity_4h` score `-0.1713` n `92` status `ready` deltaP `1.3454` edge `0.053` maxDD `-1.0997`
- `market_context_high->commodity_1h` score `-0.1738` n `92` status `ready` deltaP `4.8685` edge `0.0014` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.3306` n `92` status `ready` deltaP `6.7471` edge `-0.002` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.4098` n `92` status `ready` deltaP `-1.2692` edge `0.0012` maxDD `-0.2889`
- `market_context_high->fx_24h` score `-0.5096` n `92` status `ready` deltaP `14.855` edge `0.0382` maxDD `-5.0429`
- `market_context_high->index_4h` score `-0.7437` n `92` status `ready` deltaP `-4.5135` edge `0.0269` maxDD `-0.3725`
- `market_context_high->equity_1h` score `-0.7439` n `92` status `ready` deltaP `-1.4905` edge `-0.0004` maxDD `-3.1358`
- `market_context_high->metal_1h` score `-1.5398` n `92` status `ready` deltaP `-7.6803` edge `-0.0146` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
