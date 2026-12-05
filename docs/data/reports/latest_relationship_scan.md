# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T15:07:40.574718+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3929`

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

- `market_context_high->unknown_4h` score `749.0705` n `58` status `ready` deltaP `2.0869` edge `62.4153` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `59.6348` n `58` status `ready` deltaP `63.7153` edge `4.5448` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `51.151` n `58` status `ready` deltaP `61.6319` edge `3.8517` maxDD `0.0`
- `market_context_high->equity_24h` score `24.7009` n `58` status `ready` deltaP `32.9861` edge `1.8385` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.206` n `58` status `ready` deltaP `50.2786` edge `1.6573` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.3574` n `58` status `ready` deltaP `44.0286` edge `1.2973` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.7075` n `58` status `ready` deltaP `40.4214` edge `0.5485` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.3286` n `58` status `ready` deltaP `34.0622` edge `0.4115` maxDD `-1.229`
- `market_context_high->index_24h` score `5.2966` n `58` status `ready` deltaP `33.5069` edge `0.218` maxDD `0.0`
- `market_context_high->index_4h` score `1.9242` n `58` status `ready` deltaP `20.164` edge `0.0536` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.7889` n `58` status `ready` deltaP `9.586` edge `0.2898` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5131` n `58` status `ready` deltaP `8.3884` edge `0.2378` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.12` n `58` status `ready` deltaP `11.8324` edge `0.0907` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3391` n `58` status `ready` deltaP `10.5616` edge `0.0014` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0905` n `58` status `ready` deltaP `4.8782` edge `0.005` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1863` n `58` status `ready` deltaP `4.4187` edge `0.0028` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.368` n `58` status `ready` deltaP `7.1646` edge `-0.0079` maxDD `-1.3089`
- `market_context_high->equity_1h` score `-0.4436` n `58` status `ready` deltaP `3.0818` edge `0.0264` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6505` n `58` status `ready` deltaP `11.4463` edge `0.02` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7445` n `58` status `ready` deltaP `-15.5277` edge `-0.0436` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
