# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T03:07:35.376642+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12649`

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

- `market_context_high->unknown_24h` score `493.6916` n `184` status `ready` deltaP `0.8651` edge `41.1352` maxDD `0.0`
- `news_risk_high->unknown_24h` score `472.2752` n `74` status `ready` deltaP `0.8651` edge `39.3505` maxDD `0.0`
- `risk_on_high->unknown_24h` score `381.2804` n `58` status `ready` deltaP `0.8651` edge `31.7676` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `381.2804` n `58` status `ready` deltaP `0.8651` edge `31.7676` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.5666` n `233` status `ready` deltaP `6.3226` edge `11.014` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.1005` n `58` status `ready` deltaP `9.7561` edge `8.11` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.1005` n `58` status `ready` deltaP `9.7561` edge `8.11` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8465` n `74` status `ready` deltaP `-6.0527` edge `0.8885` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0269` n `58` status `ready` deltaP `34.1248` edge `0.0459` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0269` n `58` status `ready` deltaP `34.1248` edge `0.0459` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.5618` n `74` status `ready` deltaP `22.2014` edge `0.2805` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.7539` n `74` status `ready` deltaP `21.2288` edge `-0.0376` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.7283` n `74` status `ready` deltaP `16.0514` edge `-0.0031` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.6557` n `74` status `ready` deltaP `11.8587` edge `0.0014` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6457` n `74` status `ready` deltaP `16.5211` edge `0.0016` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.5933` n `184` status `ready` deltaP `19.0199` edge `0.0274` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.1448` n `58` status `ready` deltaP `10.6497` edge `0.001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1448` n `58` status `ready` deltaP `10.6497` edge `0.001` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0792` n `74` status `ready` deltaP `5.4216` edge `-0.0024` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1258` n `58` status `ready` deltaP `4.4962` edge `0.0013` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
