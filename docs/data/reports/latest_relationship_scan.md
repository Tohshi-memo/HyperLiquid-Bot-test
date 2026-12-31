# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T05:52:30.622196+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12685`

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

- `news_risk_high->unknown_24h` score `397.507` n `83` status `ready` deltaP `0.8681` edge `33.1198` maxDD `0.0`
- `risk_on_high->unknown_24h` score `397.063` n `54` status `ready` deltaP `0.8681` edge `33.0828` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `397.063` n `54` status `ready` deltaP `0.8681` edge `33.0828` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.939` n `225` status `ready` deltaP `0.8681` edge `26.6558` maxDD `0.0`
- `risk_on_high->unknown_4h` score `126.4534` n `54` status `ready` deltaP `6.4024` edge `10.4951` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `126.4534` n `54` status `ready` deltaP `6.4024` edge `10.4951` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.1294` n `235` status `ready` deltaP `2.1471` edge `4.6804` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.6489` n `83` status `ready` deltaP `-6.1034` edge `2.9557` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `5.6444` n `83` status `ready` deltaP `41.9344` edge `0.2319` maxDD `-0.2877`
- `risk_on_high->fx_24h` score `5.4152` n `54` status `ready` deltaP `54.8611` edge `0.0988` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.4152` n `54` status `ready` deltaP `54.8611` edge `0.0988` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `2.0688` n `83` status `ready` deltaP `29.6269` edge `0.296` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.681` n `83` status `ready` deltaP `13.0919` edge `0.3583` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.2898` n `54` status `ready` deltaP `19.6928` edge `0.0123` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2898` n `54` status `ready` deltaP `19.6928` edge `0.0123` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8035` n `83` status `ready` deltaP `16.4671` edge `0.0014` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5774` n `83` status `ready` deltaP `13.2638` edge `0.0092` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2766` n `83` status `ready` deltaP `9.3211` edge `0.0009` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2371` n `83` status `ready` deltaP `13.9141` edge `0.0006` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0152` n `54` status `ready` deltaP `6.3983` edge `0.0028` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
