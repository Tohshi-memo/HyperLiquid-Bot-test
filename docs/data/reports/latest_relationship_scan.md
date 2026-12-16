# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T09:07:42.768477+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `778.0889` n `39` status `ready` deltaP `2.0638` edge `64.8342` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `68.1747` n `39` status `ready` deltaP `-2.8312` edge `5.7098` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.9024` n `39` status `ready` deltaP `43.4162` edge `0.3653` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.7151` n `39` status `ready` deltaP `21.49` edge `0.0338` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1197` n `39` status `ready` deltaP `18.4686` edge `0.0048` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8419` n `39` status `ready` deltaP `15.2518` edge `0.0394` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4493` n `39` status `ready` deltaP `11.2199` edge `0.0085` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.3832` n `39` status `ready` deltaP `-5.2319` edge `0.0085` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.7043` n `39` status `ready` deltaP `-7.7768` edge `0.0002` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7166` n `39` status `ready` deltaP `-1.6007` edge `-0.0011` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-1.2828` n `39` status `ready` deltaP `9.6389` edge `-0.0516` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.7864` n `39` status `ready` deltaP `-5.9612` edge `-0.0369` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.9191` n `39` status `ready` deltaP `-15.5449` edge `0.0025` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.2462` n `39` status `ready` deltaP `-9.8726` edge `-0.1005` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.349` n `39` status `ready` deltaP `-18.8969` edge `0.066` maxDD `-1.5283`
- `news_risk_high->fx_24h` score `-2.7576` n `39` status `ready` deltaP `-14.8505` edge `-0.0222` maxDD `-1.3545`
- `news_risk_high->equity_4h` score `-2.9777` n `39` status `ready` deltaP `-11.3587` edge `-0.0715` maxDD `-4.0731`
- `news_risk_high->crypto_alt_1h` score `-3.2336` n `39` status `ready` deltaP `-17.0045` edge `-0.0636` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.9062` n `39` status `ready` deltaP `-22.1701` edge `-0.1136` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.1856` n `39` status `ready` deltaP `-39.2361` edge `0.2415` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
