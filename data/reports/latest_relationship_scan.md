# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T15:07:31.966070+00:00`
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

- `news_risk_high->unknown_24h` score `1081.0158` n `32` status `ready` deltaP `9.5321` edge `90.0211` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8753` n `74` status `ready` deltaP `-3.3581` edge `1.7896` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.4906` n `32` status `ready` deltaP `41.7569` edge `0.1081` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2879` n `32` status `ready` deltaP `43.1542` edge `-0.0137` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6063` n `32` status `ready` deltaP `32.8964` edge `0.0232` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7599` n `70` status `ready` deltaP `21.1411` edge `-0.0003` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.3413` n `70` status `ready` deltaP `14.743` edge `0.0034` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_24h` score `-0.0336` n `132` status `ready` deltaP `12.6687` edge `0.0312` maxDD `-1.2636`
- `market_context_high->metal_24h` score `-0.1587` n `132` status `ready` deltaP `5.2754` edge `0.0594` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2391` n `74` status `ready` deltaP `-0.3075` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2889` n `74` status `ready` deltaP `4.8026` edge `0.0295` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3189` n `132` status `ready` deltaP `4.7405` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4699` n `132` status `ready` deltaP `1.6376` edge `0.0009` maxDD `-0.7644`
- `market_context_high->commodity_4h` score `-0.5461` n `132` status `ready` deltaP `9.4512` edge `-0.0021` maxDD `-2.8067`
- `market_context_high->equity_24h` score `-0.5837` n `132` status `ready` deltaP `8.5736` edge `0.3332` maxDD `-20.2155`
- `news_risk_high->crypto_major_1h` score `-0.6613` n `74` status `ready` deltaP `1.9583` edge `-0.0028` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7517` n `132` status `ready` deltaP `-1.3655` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->index_4h` score `-0.8018` n `132` status `ready` deltaP `-0.91` edge `0.0098` maxDD `-0.8553`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
