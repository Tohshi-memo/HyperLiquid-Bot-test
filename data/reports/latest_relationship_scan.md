# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T23:37:29.211551+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12086`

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

- `news_risk_high->unknown_24h` score `995.879` n `39` status `ready` deltaP `6.9324` edge `82.9437` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6897` n `74` status `ready` deltaP `-3.0587` edge `1.6888` maxDD `-1.2083`
- `market_context_high->equity_24h` score `4.9391` n `98` status `ready` deltaP `23.6904` edge `0.5371` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.7092` n `39` status `ready` deltaP `34.1821` edge `0.0232` maxDD `-0.0254`
- `market_context_high->index_24h` score `2.1645` n `98` status `ready` deltaP `29.4486` edge `0.0454` maxDD `-1.2412`
- `news_risk_high->commodity_24h` score `1.8416` n `39` status `ready` deltaP `29.7827` edge `0.0876` maxDD `-1.0044`
- `market_context_high->metal_24h` score `1.7556` n `98` status `ready` deltaP `21.3985` edge `0.1031` maxDD `-3.6233`
- `news_risk_high->metal_24h` score `1.3736` n `39` status `ready` deltaP `25.8988` edge `-0.0261` maxDD `-0.234`
- `news_risk_high->metal_4h` score `1.2777` n `74` status `ready` deltaP `22.4538` edge `0.0` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7745` n `74` status `ready` deltaP `17.7406` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2138` n `74` status `ready` deltaP `7.9665` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1748` n `125` status `ready` deltaP `7.1976` edge `0.0012` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.204` n `74` status `ready` deltaP `6.0002` edge `0.0324` maxDD `-3.8849`
- `market_context_high->index_4h` score `-0.2877` n `113` status `ready` deltaP `3.3725` edge `0.0123` maxDD `-0.7333`
- `news_risk_high->index_1h` score `-0.3014` n `74` status `ready` deltaP `-1.5051` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3543` n `125` status `ready` deltaP `3.9557` edge `0.0069` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.5912` n `74` status `ready` deltaP `3.0062` edge `-0.0008` maxDD `-5.2699`
- `news_risk_high->crypto_alt_4h` score `-0.7975` n `74` status `ready` deltaP `13.4023` edge `0.0462` maxDD `-13.0232`
- `market_context_high->commodity_4h` score `-0.8257` n `113` status `ready` deltaP `4.0039` edge `-0.0058` maxDD `-2.8067`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
