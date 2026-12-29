# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T12:22:30.148112+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12470`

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

- `news_risk_high->unknown_24h` score `419.1092` n `74` status `ready` deltaP `0.8651` edge `34.92` maxDD `0.0`
- `market_context_high->unknown_24h` score `352.3316` n `220` status `ready` deltaP `0.8651` edge `29.3552` maxDD `0.0`
- `risk_on_high->unknown_24h` score `328.1144` n `58` status `ready` deltaP `0.8651` edge `27.3371` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `328.1144` n `58` status `ready` deltaP `0.8651` edge `27.3371` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.7617` n `233` status `ready` deltaP `4.9506` edge `10.7894` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `95.2955` n `58` status `ready` deltaP `8.3841` edge `7.8854` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `95.2955` n `58` status `ready` deltaP `8.3841` edge `7.8854` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.7491` n `74` status `ready` deltaP `-6.9509` edge `1.2197` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2031` n `58` status `ready` deltaP `35.6819` edge `0.0502` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2031` n `58` status `ready` deltaP `35.6819` edge `0.0502` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0179` n `74` status `ready` deltaP `26.0076` edge `0.3136` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8672` n `74` status `ready` deltaP `18.9601` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6461` n `74` status `ready` deltaP `11.709` edge `0.0016` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.2888` n `58` status `ready` deltaP `13.0887` edge `0.0032` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2888` n `58` status `ready` deltaP `13.0887` edge `0.0032` maxDD `-0.2748`
- `news_risk_high->metal_4h` score `0.2286` n `74` status `ready` deltaP `11.9355` edge `-0.0173` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.1771` n `74` status `ready` deltaP `17.7686` edge `-0.0626` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0159` n `74` status `ready` deltaP `4.0743` edge `-0.0056` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.132` n `58` status `ready` deltaP `4.3465` edge `0.0015` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.132` n `58` status `ready` deltaP `4.3465` edge `0.0015` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
