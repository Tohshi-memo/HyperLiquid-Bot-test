# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T00:52:23.486923+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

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

- `market_context_high->unknown_4h` score `326.1433` n `111` status `ready` deltaP `1.8567` edge `27.1729` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `8.6295` n `111` status `ready` deltaP `18.1823` edge `1.9052` maxDD `-57.2719`
- `market_context_high->equity_24h` score `8.0616` n `111` status `ready` deltaP `17.272` edge `0.5763` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.5742` n `111` status `ready` deltaP `40.4045` edge `0.2875` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `3.446` n `111` status `ready` deltaP `18.6745` edge `0.7857` maxDD `-24.8059`
- `market_context_high->index_24h` score `2.1225` n `111` status `ready` deltaP `18.5201` edge `0.0842` maxDD `-0.1303`
- `market_context_high->fx_1h` score `0.5336` n `111` status `ready` deltaP `10.6517` edge `0.0018` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.2332` n `111` status `ready` deltaP `15.7517` edge `0.0448` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.2432` n `111` status `ready` deltaP `3.4445` edge `0.002` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.2466` n `111` status `ready` deltaP `5.7859` edge `0.0008` maxDD `-1.3462`
- `market_context_high->crypto_major_1h` score `-0.3725` n `111` status `ready` deltaP `1.18` edge `0.1432` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.6066` n `111` status `ready` deltaP `-4.046` edge `0.0004` maxDD `-0.4295`
- `market_context_high->equity_4h` score `-0.7727` n `111` status `ready` deltaP `-0.9764` edge `0.1106` maxDD `-6.9193`
- `market_context_high->commodity_4h` score `-0.7791` n `111` status `ready` deltaP `-1.1866` edge `0.0426` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.8627` n `111` status `ready` deltaP `-2.0863` edge `-0.0039` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.9347` n `111` status `ready` deltaP `-6.6017` edge `-0.0131` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.5518` n `111` status `ready` deltaP `-3.3245` edge `0.0787` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.8229` n `111` status `ready` deltaP `-11.205` edge `0.0158` maxDD `-0.984`
- `market_context_high->crypto_alt_4h` score `-2.3035` n `111` status `ready` deltaP `7.1989` edge `0.4105` maxDD `-48.9722`
- `market_context_high->metal_4h` score `-2.8654` n `111` status `ready` deltaP `-16.1531` edge `-0.0379` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
