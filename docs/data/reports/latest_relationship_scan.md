# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T21:37:53.730494+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12989`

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

- `risk_on_high->unknown_24h` score `416.701` n `54` status `ready` deltaP `0.8681` edge `34.7193` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `416.701` n `54` status `ready` deltaP `0.8681` edge `34.7193` maxDD `0.0`
- `news_risk_high->unknown_24h` score `410.7934` n `74` status `ready` deltaP `0.8681` edge `34.227` maxDD `0.0`
- `market_context_high->unknown_24h` score `289.7062` n `235` status `ready` deltaP `0.8681` edge `24.1364` maxDD `0.0`
- `risk_on_high->unknown_4h` score `100.7208` n `54` status `ready` deltaP `7.4695` edge `8.3436` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `100.7208` n `54` status `ready` deltaP `7.4695` edge `8.3436` maxDD `0.0`
- `market_context_high->unknown_4h` score `75.8844` n `241` status `ready` deltaP `2.9052` edge `6.3216` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.1672` n `83` status `ready` deltaP `-5.6543` edge `2.9959` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.82` n `54` status `ready` deltaP `49.1319` edge `0.0874` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.82` n `54` status `ready` deltaP `49.1319` edge `0.0874` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8811` n `74` status `ready` deltaP `37.1434` edge `0.1169` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8593` n `74` status `ready` deltaP `25.0891` edge `0.2994` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.7068` n `74` status `ready` deltaP `13.6637` edge `0.3578` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `1.0291` n `83` status `ready` deltaP `16.4671` edge `0.0202` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9977` n `54` status `ready` deltaP `16.4916` edge `0.0093` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9977` n `54` status `ready` deltaP `16.4916` edge `0.0093` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.233` n `83` status `ready` deltaP `8.5726` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.2161` n `83` status `ready` deltaP `3.6253` edge `0.0924` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.1939` n `83` status `ready` deltaP `4.9798` edge `0.078` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
