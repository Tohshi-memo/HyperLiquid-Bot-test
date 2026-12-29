# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T21:52:35.462596+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13004`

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

- `news_risk_high->unknown_24h` score `383.7129` n `74` status `ready` deltaP `0.8666` edge `31.9703` maxDD `0.0`
- `market_context_high->unknown_24h` score `331.3041` n `227` status `ready` deltaP `0.8666` edge `27.6029` maxDD `0.0`
- `risk_on_high->unknown_24h` score `292.7181` n `58` status `ready` deltaP `0.8666` edge `24.3874` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `292.7181` n `58` status `ready` deltaP `0.8666` edge `24.3874` maxDD `0.0`
- `market_context_high->unknown_4h` score `104.0472` n `250` status `ready` deltaP `3.9646` edge `8.6531` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `95.8712` n `58` status `ready` deltaP `7.1646` edge `7.9415` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `95.8712` n `58` status `ready` deltaP `7.1646` edge `7.9415` maxDD `0.0`
- `news_risk_high->unknown_1h` score `17.9143` n `74` status `ready` deltaP `-7.2503` edge `1.5688` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2462` n `58` status `ready` deltaP `35.5913` edge `0.0544` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2462` n `58` status `ready` deltaP `35.5913` edge `0.0544` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7047` n `74` status `ready` deltaP `25.1159` edge `0.2794` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9972` n `74` status `ready` deltaP `20.1796` edge `0.0065` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8645` n `74` status `ready` deltaP `16.5087` edge `0.0052` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.7647` n `74` status `ready` deltaP `13.0563` edge `0.0025` maxDD `-0.0655`
- `news_risk_high->metal_24h` score `0.5802` n `74` status `ready` deltaP `20.7667` edge `-0.049` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.3733` n `58` status `ready` deltaP `14.3082` edge `0.0059` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3733` n `58` status `ready` deltaP `14.3082` edge `0.0059` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.129` n `74` status `ready` deltaP `6.1701` edge `-0.001` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0549` n `58` status `ready` deltaP `5.6938` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0549` n `58` status `ready` deltaP `5.6938` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
