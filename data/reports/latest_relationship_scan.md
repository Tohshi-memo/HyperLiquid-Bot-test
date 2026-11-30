# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T00:07:34.187214+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8232`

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

- `market_context_high->commodity_24h` score `2.6004` n `67` status `ready` deltaP `31.7371` edge `0.0437` maxDD `-2.4199`
- `market_context_high->equity_24h` score `2.3685` n `67` status `ready` deltaP `15.7702` edge `0.1119` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.6547` n `67` status `ready` deltaP `15.1172` edge `0.0098` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4953` n `67` status `ready` deltaP `13.166` edge `0.0062` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3572` n `83` status `ready` deltaP `10.084` edge `0.0007` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0323` n `82` status `ready` deltaP `5.4878` edge `0.0057` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3384` n `83` status `ready` deltaP `1.5078` edge `0.0024` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3417` n `83` status `ready` deltaP `-0.5952` edge `0.0064` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6137` n `83` status `ready` deltaP `-3.4611` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8079` n `67` status `ready` deltaP `4.7341` edge `-0.0304` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.012` n `82` status `ready` deltaP `-1.0671` edge `-0.0036` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1169` n `83` status `ready` deltaP `-3.2898` edge `-0.0282` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1617` n `82` status `ready` deltaP `-23.6281` edge `0.0149` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3161` n `82` status `ready` deltaP `-16.3109` edge `-0.0134` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7786` n `82` status `ready` deltaP `-10.8232` edge `-0.0804` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.6272` n `83` status `ready` deltaP `-9.1858` edge `-0.0422` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.4289` n `82` status `ready` deltaP `-5.4878` edge `-0.0541` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.7009` n `83` status `ready` deltaP `-13.7274` edge `-0.1272` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.2262` n `82` status `ready` deltaP `-23.0183` edge `-0.3994` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3126` n `67` status `ready` deltaP `-27.8192` edge `-0.4066` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
