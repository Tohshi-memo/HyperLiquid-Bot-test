# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T18:52:40.416086+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12611`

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

- `news_risk_high->unknown_24h` score `384.3788` n `74` status `ready` deltaP `0.8651` edge `32.0258` maxDD `0.0`
- `market_context_high->unknown_24h` score `331.97` n `227` status `ready` deltaP `0.8651` edge `27.6584` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.384` n `58` status `ready` deltaP `0.8651` edge `24.4429` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.384` n `58` status `ready` deltaP `0.8651` edge `24.4429` maxDD `0.0`
- `market_context_high->unknown_4h` score `121.4319` n `238` status `ready` deltaP `3.8033` edge `10.1029` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.2368` n `58` status `ready` deltaP `7.1646` edge `8.0553` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.2368` n `58` status `ready` deltaP `7.1646` edge `8.0553` maxDD `0.0`
- `news_risk_high->unknown_1h` score `17.4667` n `74` status `ready` deltaP `-7.2503` edge `1.5315` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2271` n `58` status `ready` deltaP `35.6819` edge `0.0522` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2271` n `58` status `ready` deltaP `35.6819` edge `0.0522` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7779` n `74` status `ready` deltaP `25.1426` edge `0.2886` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9462` n `74` status `ready` deltaP `19.7223` edge `0.0053` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7647` n `74` status `ready` deltaP `13.0563` edge `0.0025` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.6365` n `74` status `ready` deltaP `14.6794` edge `-0.0016` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.3401` n `58` status `ready` deltaP `13.8509` edge `0.0047` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3401` n `58` status `ready` deltaP `13.8509` edge `0.0047` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.2806` n `74` status `ready` deltaP `18.8067` edge `-0.0609` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `0.0971` n `74` status `ready` deltaP `5.721` edge `-0.0021` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0549` n `58` status `ready` deltaP `5.6938` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0549` n `58` status `ready` deltaP `5.6938` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
