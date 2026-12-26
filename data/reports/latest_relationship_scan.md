# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T23:52:33.164087+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12070`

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

- `news_risk_high->unknown_24h` score `990.9811` n `40` status `ready` deltaP `6.7591` edge `82.5367` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6813` n `74` status `ready` deltaP `-3.0587` edge `1.6881` maxDD `-1.2083`
- `market_context_high->equity_24h` score `5.1587` n `97` status `ready` deltaP `24.2956` edge `0.5472` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.7297` n `40` status `ready` deltaP `34.3934` edge `0.0235` maxDD `-0.0254`
- `market_context_high->index_24h` score `2.2347` n `97` status `ready` deltaP `30.206` edge `0.0462` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8399` n `97` status `ready` deltaP `22.198` edge `0.1048` maxDD `-3.6233`
- `news_risk_high->commodity_24h` score `1.674` n `40` status `ready` deltaP `27.8596` edge `0.0844` maxDD `-1.108`
- `news_risk_high->metal_4h` score `1.2777` n `74` status `ready` deltaP `22.4538` edge `0.0` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `1.1326` n `40` status `ready` deltaP `23.8475` edge `-0.0278` maxDD `-0.2772`
- `news_risk_high->fx_4h` score `0.7623` n `74` status `ready` deltaP `17.5882` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2138` n `74` status `ready` deltaP `7.9665` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.2086` n `125` status `ready` deltaP `6.5473` edge `0.0012` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.215` n `74` status `ready` deltaP `5.8505` edge `0.032` maxDD `-3.8849`
- `market_context_high->index_4h` score `-0.2544` n `113` status `ready` deltaP `3.3725` edge `0.0124` maxDD `-0.7333`
- `news_risk_high->index_1h` score `-0.2936` n `74` status `ready` deltaP `-1.3554` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3543` n `125` status `ready` deltaP `3.9557` edge `0.0069` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.5928` n `74` status `ready` deltaP `3.0062` edge `-0.001` maxDD `-5.2699`
- `market_context_high->commodity_4h` score `-0.7955` n `113` status `ready` deltaP `4.0039` edge `-0.0061` maxDD `-2.8067`
- `news_risk_high->crypto_alt_4h` score `-0.8084` n `74` status `ready` deltaP `13.4023` edge `0.0448` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
