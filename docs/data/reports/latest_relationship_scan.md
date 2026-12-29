# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T08:37:39.354036+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12487`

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

- `news_risk_high->unknown_24h` score `430.5151` n `74` status `ready` deltaP `0.8636` edge `35.8705` maxDD `0.0`
- `market_context_high->unknown_24h` score `424.9831` n `206` status `ready` deltaP `0.8636` edge `35.4095` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.5203` n `58` status `ready` deltaP `0.8636` edge `28.2876` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.5203` n `58` status `ready` deltaP `0.8636` edge `28.2876` maxDD `0.0`
- `market_context_high->unknown_4h` score `131.079` n `233` status `ready` deltaP `6.6275` edge `10.888` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.6129` n `58` status `ready` deltaP `10.061` edge `7.984` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.6129` n `58` status `ready` deltaP `10.061` edge `7.984` maxDD `0.0`
- `news_risk_high->unknown_1h` score `14.3958` n `74` status `ready` deltaP `-6.3521` edge `1.2696` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1599` n `58` status `ready` deltaP `35.4267` edge `0.0483` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1599` n `58` status `ready` deltaP `35.4267` edge `0.0483` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.9829` n `74` status `ready` deltaP `25.86` edge `0.3101` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9098` n `74` status `ready` deltaP `19.4174` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.3462` n `74` status `ready` deltaP `12.8502` edge `-0.0136` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.3165` n `58` status `ready` deltaP `13.546` edge `0.0037` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3165` n `58` status `ready` deltaP `13.546` edge `0.0037` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.2666` n `74` status `ready` deltaP `17.7169` edge `-0.0548` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.1315` n `206` status `ready` deltaP `14.9714` edge `0.0197` maxDD `-1.3507`
- `news_risk_high->metal_1h` score `-0.0166` n `74` status `ready` deltaP `4.0743` edge `-0.0057` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
