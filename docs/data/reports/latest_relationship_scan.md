# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T18:22:43.075311+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10044`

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

- `market_context_high->commodity_24h` score `3.3409` n `38` status `ready` deltaP `35.5994` edge `0.0842` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.5582` n `38` status `ready` deltaP `19.6089` edge `-0.0169` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.2308` n `100` status `ready` deltaP `8.4085` edge `0.0153` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2584` n `100` status `ready` deltaP `0.9042` edge `0.0068` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6537` n `100` status `ready` deltaP `-1.1976` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8452` n `100` status `ready` deltaP `3.2744` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9445` n `100` status `ready` deltaP `0.0` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.0294` n `38` status `ready` deltaP `-14.5742` edge `0.0547` maxDD `-2.1612`
- `market_context_high->crypto_alt_1h` score `-1.3235` n `100` status `ready` deltaP `-1.7006` edge `-0.056` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3579` n `100` status `ready` deltaP `-9.8293` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6065` n `100` status `ready` deltaP `-11.497` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->index_24h` score `-2.0825` n `38` status `ready` deltaP `-21.8659` edge `-0.0069` maxDD `-0.8122`
- `market_context_high->crypto_major_1h` score `-2.5021` n `100` status `ready` deltaP `-2.5988` edge `-0.0606` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2346` n `100` status `ready` deltaP `-14.2934` edge `-0.0657` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3352` n `100` status `ready` deltaP `-15.8963` edge `-0.1169` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.128` n `100` status `ready` deltaP `-5.2195` edge `-0.1917` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.6697` n `38` status `ready` deltaP `-7.0541` edge `-0.3885` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-5.696` n `100` status `ready` deltaP `2.3232` edge `-0.1483` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-7.8495` n `38` status `ready` deltaP `-30.1992` edge `-0.5411` maxDD `-12.7806`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
