# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T11:37:38.810676+00:00`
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

- `news_risk_high->unknown_24h` score `428.0912` n `74` status `ready` deltaP `0.8651` edge `35.6685` maxDD `0.0`
- `market_context_high->unknown_24h` score `355.4456` n `217` status `ready` deltaP `0.8651` edge `29.6147` maxDD `0.0`
- `risk_on_high->unknown_24h` score `337.0964` n `58` status `ready` deltaP `0.8651` edge `28.0856` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `337.0964` n `58` status `ready` deltaP `0.8651` edge `28.0856` maxDD `0.0`
- `market_context_high->unknown_4h` score `130.1137` n `233` status `ready` deltaP `5.2555` edge `10.8167` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `95.6475` n `58` status `ready` deltaP `8.689` edge `7.9127` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `95.6475` n `58` status `ready` deltaP `8.689` edge `7.9127` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.8126` n `74` status `ready` deltaP `-6.6515` edge `1.223` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2007` n `58` status `ready` deltaP `35.6819` edge `0.05` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2007` n `58` status `ready` deltaP `35.6819` edge `0.05` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0124` n `74` status `ready` deltaP `26.0076` edge `0.3129` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8696` n `74` status `ready` deltaP `18.9601` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6341` n `74` status `ready` deltaP `11.5593` edge `0.0016` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.2903` n `58` status `ready` deltaP `13.0887` edge `0.0034` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2903` n `58` status `ready` deltaP `13.0887` edge `0.0034` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1855` n `74` status `ready` deltaP `17.7686` edge `-0.0619` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.1812` n `74` status `ready` deltaP `11.4782` edge `-0.0182` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `-0.0151` n `74` status `ready` deltaP `4.0743` edge `-0.0055` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1398` n `58` status `ready` deltaP `4.1968` edge `0.0015` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1398` n `58` status `ready` deltaP `4.1968` edge `0.0015` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
