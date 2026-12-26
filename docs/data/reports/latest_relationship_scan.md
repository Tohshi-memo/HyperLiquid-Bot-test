# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T14:22:32.995579+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12562`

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

- `news_risk_high->unknown_24h` score `1088.0496` n `32` status `ready` deltaP `9.7054` edge `90.6061` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8022` n `74` status `ready` deltaP `-3.8072` edge `1.7865` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.4346` n `32` status `ready` deltaP `41.237` edge `0.1069` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2891` n `32` status `ready` deltaP `43.1542` edge `-0.0136` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6087` n `32` status `ready` deltaP `32.8964` edge `0.0234` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7169` n `67` status `ready` deltaP `20.3586` edge `-0.0006` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5647` n `74` status `ready` deltaP `10.6611` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.2542` n `67` status `ready` deltaP `13.1439` edge `0.0029` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.1189` n `135` status `ready` deltaP `6.1172` edge `0.0571` maxDD `-3.6233`
- `market_context_high->index_24h` score `-0.1944` n `135` status `ready` deltaP `11.7864` edge `0.0302` maxDD `-1.3627`
- `news_risk_high->index_1h` score `-0.2383` n `74` status `ready` deltaP `-0.3075` edge `-0.0013` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.2708` n `135` status `ready` deltaP `5.6665` edge `0.0062` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.2998` n `74` status `ready` deltaP `4.6529` edge `0.0291` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.5298` n `135` status `ready` deltaP `0.5433` edge `0.0008` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5725` n `135` status `ready` deltaP `8.9284` edge `-0.002` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6816` n `74` status `ready` deltaP `1.6589` edge `-0.0034` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.6829` n `135` status `ready` deltaP `-0.5201` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->index_4h` score `-0.8718` n `135` status `ready` deltaP `-2.0043` edge `0.0091` maxDD `-0.9337`
- `market_context_high->equity_24h` score `-0.9006` n `135` status `ready` deltaP `7.6744` edge `0.3223` maxDD `-21.1141`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
