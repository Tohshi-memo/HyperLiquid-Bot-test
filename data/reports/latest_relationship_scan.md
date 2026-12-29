# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T07:37:32.228278+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12517`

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

- `market_context_high->unknown_24h` score `451.6543` n `202` status `ready` deltaP `0.8636` edge `37.6321` maxDD `0.0`
- `news_risk_high->unknown_24h` score `430.6507` n `74` status `ready` deltaP `0.8636` edge `35.8818` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.6559` n `58` status `ready` deltaP `0.8636` edge `28.2989` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.6559` n `58` status `ready` deltaP `0.8636` edge `28.2989` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.3066` n `233` status `ready` deltaP `6.6275` edge `10.9903` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.8405` n `58` status `ready` deltaP `10.061` edge `8.0863` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.8405` n `58` status `ready` deltaP `10.061` edge `8.0863` maxDD `0.0`
- `news_risk_high->unknown_1h` score `14.2602` n `74` status `ready` deltaP `-6.2024` edge `1.2573` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1226` n `58` status `ready` deltaP `35.0813` edge `0.0475` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1226` n `58` status `ready` deltaP `35.0813` edge `0.0475` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.9158` n `74` status `ready` deltaP `25.1692` edge `0.3061` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.855` n `74` status `ready` deltaP `18.8077` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6712` n `74` status `ready` deltaP `12.0084` edge `0.0017` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.4118` n `74` status `ready` deltaP `13.4599` edge `-0.0122` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.356` n `74` status `ready` deltaP `18.235` edge `-0.0508` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.2827` n `202` status `ready` deltaP `15.9622` edge `0.0219` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.2809` n `58` status `ready` deltaP `12.9363` edge `0.0032` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2809` n `58` status `ready` deltaP `12.9363` edge `0.0032` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0028` n `74` status `ready` deltaP `4.3737` edge `-0.0052` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1156` n `58` status `ready` deltaP `4.6459` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
