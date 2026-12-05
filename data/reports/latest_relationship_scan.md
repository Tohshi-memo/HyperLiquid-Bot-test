# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T03:37:32.765724+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6574`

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

- `market_context_high->unknown_4h` score `444.3` n `100` status `ready` deltaP `1.811` edge `37.0196` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `14.7675` n `100` status `ready` deltaP `24.3264` edge `2.3875` maxDD `-39.8461`
- `market_context_high->equity_24h` score `11.3734` n `100` status `ready` deltaP `21.6944` edge `0.8228` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `6.5468` n `100` status `ready` deltaP `24.5671` edge `0.9914` maxDD `-16.2679`
- `market_context_high->commodity_24h` score `6.1178` n `100` status `ready` deltaP `41.125` edge `0.328` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.4013` n `100` status `ready` deltaP `25.5208` edge `0.1133` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `1.6328` n `100` status `ready` deltaP `11.9939` edge `0.6603` maxDD `-31.1403`
- `market_context_high->fx_1h` score `0.5179` n `100` status `ready` deltaP `10.5449` edge `0.0012` maxDD `-0.2674`
- `market_context_high->crypto_alt_24h` score `0.1653` n `100` status `ready` deltaP `19.6319` edge `1.2874` maxDD `-97.7673`
- `market_context_high->equity_4h` score `0.0422` n `100` status `ready` deltaP `3.6646` edge `0.1596` maxDD `-4.9559`
- `market_context_high->crypto_major_1h` score `0.0297` n `100` status `ready` deltaP `2.8862` edge `0.1648` maxDD `-11.7517`
- `market_context_high->commodity_1h` score `-0.2729` n `100` status `ready` deltaP `2.994` edge `0.0012` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3872` n `100` status `ready` deltaP `13.375` edge `0.0409` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.5079` n `100` status `ready` deltaP `4.4878` edge `-0.0013` maxDD `-1.3422`
- `market_context_high->index_1h` score `-0.6186` n `100` status `ready` deltaP `-4.8443` edge `-0.0001` maxDD `-0.4198`
- `market_context_high->commodity_4h` score `-0.8593` n `100` status `ready` deltaP `-1.4146` edge `0.0474` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9742` n `100` status `ready` deltaP `-3.2395` edge `-0.0105` maxDD `-3.7569`
- `market_context_high->crypto_alt_1h` score `-1.001` n `100` status `ready` deltaP `-1.2635` edge `0.0988` maxDD `-13.8303`
- `market_context_high->metal_1h` score `-1.087` n `100` status `ready` deltaP `-9.2455` edge `-0.0152` maxDD `-1.0013`
- `market_context_high->index_4h` score `-1.2187` n `100` status `ready` deltaP `-7.5549` edge `0.0229` maxDD `-0.6354`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
