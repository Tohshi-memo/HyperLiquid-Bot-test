# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T12:07:34.955673+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->fx_1h` score `-0.2179` n `118` status `ready` deltaP `3.641` edge `-0.0005` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.3011` n `104` status `ready` deltaP `6.4904` edge `0.0176` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.7488` n `118` status `ready` deltaP `-4.8843` edge `-0.0079` maxDD `-1.1093`
- `market_context_high->fx_4h` score `-0.7934` n `118` status `ready` deltaP `4.0176` edge `0.0018` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.8359` n `118` status `ready` deltaP `3.103` edge `-0.0161` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.4351` n `118` status `ready` deltaP `-4.2398` edge `-0.0097` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.703` n `118` status `ready` deltaP `-14.4197` edge `-0.0145` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9629` n `118` status `ready` deltaP `-12.1638` edge `-0.0119` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.6363` n `118` status `ready` deltaP `-6.914` edge `-0.0319` maxDD `-3.0024`
- `market_context_high->commodity_24h` score `-2.7287` n `104` status `ready` deltaP `-2.8846` edge `-0.1083` maxDD `-2.3222`
- `market_context_high->index_24h` score `-3.8265` n `104` status `ready` deltaP `-16.7201` edge `-0.0553` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.8461` n `104` status `ready` deltaP `-1.7361` edge `-0.0145` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.2822` n `118` status `ready` deltaP `-17.98` edge `-0.1675` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.5017` n `118` status `ready` deltaP `-2.098` edge `-0.2558` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1521` n `118` status `ready` deltaP `-17.9006` edge `-0.1146` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.4279` n `118` status `ready` deltaP `-10.3699` edge `-0.1356` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.8411` n `118` status `ready` deltaP `-13.3107` edge `-0.1724` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.7232` n `118` status `ready` deltaP `-6.1518` edge `-0.2512` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.8063` n `104` status `ready` deltaP `-17.9621` edge `-0.6027` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-40.8187` n `104` status `ready` deltaP `-29.8211` edge `-1.7943` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
