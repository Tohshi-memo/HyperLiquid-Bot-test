# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T16:07:32.348189+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `12730`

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

- `news_risk_high->unknown_1h` score `24.7296` n `39` status `ready` deltaP `-4.2146` edge `2.1165` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.9078` n `37` status `ready` deltaP `29.6267` edge `0.2504` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.4531` n `37` status `ready` deltaP `20.8389` edge `0.2075` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.9179` n `37` status `ready` deltaP `23.249` edge `0.0411` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7385` n `37` status `ready` deltaP `25.5933` edge `0.0039` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7825` n `39` status `ready` deltaP `13.0739` edge `-0.0006` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5196` n `39` status `ready` deltaP `10.79` edge `0.0451` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4004` n `39` status `ready` deltaP `10.6595` edge `0.0431` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.4002` n `140` status `ready` deltaP `12.3818` edge `0.0586` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3442` n `37` status `ready` deltaP `15.4747` edge `-0.0011` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.3019` n `39` status `ready` deltaP `9.5732` edge `0.0007` maxDD `-0.0655`
- `market_context_high->index_1h` score `-0.3931` n `140` status `ready` deltaP `3.2934` edge `0.0` maxDD `-0.7879`
- `market_context_high->metal_1h` score `-0.3996` n `140` status `ready` deltaP `3.5501` edge `0.0038` maxDD `-0.9622`
- `market_context_high->commodity_4h` score `-0.5504` n `140` status `ready` deltaP `9.0984` edge `-0.0003` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.591` n `140` status `ready` deltaP `0.5988` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.7866` n `140` status `ready` deltaP `4.3302` edge `0.0224` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.9603` n `140` status `ready` deltaP `-3.3624` edge `0.007` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-0.98` n `140` status `ready` deltaP `-1.4543` edge `-0.0094` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0999` n `140` status `ready` deltaP `-1.9164` edge `0.0051` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.3868` n `39` status `ready` deltaP `-8.414` edge `-0.0053` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
