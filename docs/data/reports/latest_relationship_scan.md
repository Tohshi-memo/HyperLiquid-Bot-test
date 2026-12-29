# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T07:52:34.488176+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12495`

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

- `market_context_high->unknown_24h` score `444.9103` n `203` status `ready` deltaP `0.8636` edge `37.0701` maxDD `0.0`
- `news_risk_high->unknown_24h` score `430.5991` n `74` status `ready` deltaP `0.8636` edge `35.8775` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.6043` n `58` status `ready` deltaP `0.8636` edge `28.2946` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.6043` n `58` status `ready` deltaP `0.8636` edge `28.2946` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.2706` n `233` status `ready` deltaP `6.6275` edge `10.9873` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.8045` n `58` status `ready` deltaP `10.061` edge `8.0833` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.8045` n `58` status `ready` deltaP `10.061` edge `8.0833` maxDD `0.0`
- `news_risk_high->unknown_1h` score `14.4678` n `74` status `ready` deltaP `-6.2024` edge `1.2746` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.125` n `58` status `ready` deltaP `35.0813` edge `0.0477` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.125` n `58` status `ready` deltaP `35.0813` edge `0.0477` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.938` n `74` status `ready` deltaP `25.3419` edge `0.3078` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8696` n `74` status `ready` deltaP `18.9601` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6712` n `74` status `ready` deltaP `12.0084` edge `0.0017` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.396` n `74` status `ready` deltaP `13.3075` edge `-0.0125` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.3266` n `74` status `ready` deltaP `18.0623` edge `-0.0521` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.2903` n `58` status `ready` deltaP `13.0887` edge `0.0034` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2903` n `58` status `ready` deltaP `13.0887` edge `0.0034` maxDD `-0.2748`
- `market_context_high->fx_24h` score `0.2471` n `203` status `ready` deltaP `15.6232` edge `0.0212` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `-0.0057` n `74` status `ready` deltaP `4.224` edge `-0.0053` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1156` n `58` status `ready` deltaP `4.6459` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
