# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T11:37:25.209310+00:00`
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

- `market_context_high->unknown_4h` score `587.0236` n `68` status `ready` deltaP `2.3404` edge `48.9097` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `49.7883` n `68` status `ready` deltaP `53.5029` edge `3.8698` maxDD `-4.197`
- `market_context_high->crypto_alt_24h` score `37.5293` n `68` status `ready` deltaP `46.926` edge `3.0419` maxDD `-14.8507`
- `market_context_high->equity_24h` score `20.8236` n `68` status `ready` deltaP `30.5556` edge `1.5316` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.7982` n `68` status `ready` deltaP `45.2564` edge `1.4068` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `11.9118` n `68` status `ready` deltaP `31.0976` edge `0.9873` maxDD `-12.1573`
- `market_context_high->commodity_24h` score `7.9081` n `68` status `ready` deltaP `41.0335` edge `0.4778` maxDD `-3.3879`
- `market_context_high->equity_4h` score `5.1345` n `68` status `ready` deltaP `24.1212` edge `0.3116` maxDD `-1.229`
- `market_context_high->index_24h` score `4.7517` n `68` status `ready` deltaP `31.0764` edge `0.1888` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.4022` n `68` status `ready` deltaP `8.6298` edge `0.2466` maxDD `-7.2824`
- `market_context_high->index_4h` score `0.9773` n `68` status `ready` deltaP `11.137` edge `0.0432` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.7274` n `68` status `ready` deltaP `3.9186` edge `0.1845` maxDD `-7.0559`
- `market_context_high->fx_1h` score `0.4814` n `68` status `ready` deltaP `10.074` edge `0.0013` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.297` n `68` status `ready` deltaP `4.1248` edge `0.0735` maxDD `-1.0997`
- `market_context_high->fx_4h` score `0.1207` n `68` status `ready` deltaP `12.6883` edge `-0.004` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `0.0019` n `68` status `ready` deltaP `7.9782` edge `0.0032` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.3275` n `68` status `ready` deltaP `2.1399` edge `0.0035` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.632` n `68` status `ready` deltaP `-1.1271` edge `0.0104` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.9221` n `68` status `ready` deltaP `11.2745` edge `0.0277` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.9822` n `68` status `ready` deltaP `-19.8888` edge `-0.045` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
