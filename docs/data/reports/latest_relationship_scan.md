# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T10:07:33.672374+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12462`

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

- `news_risk_high->unknown_24h` score `428.8592` n `74` status `ready` deltaP `0.8651` edge `35.7325` maxDD `0.0`
- `market_context_high->unknown_24h` score `391.166` n `211` status `ready` deltaP `0.8651` edge `32.5914` maxDD `0.0`
- `risk_on_high->unknown_24h` score `337.8644` n `58` status `ready` deltaP `0.8651` edge `28.1496` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `337.8644` n `58` status `ready` deltaP `0.8651` edge `28.1496` maxDD `0.0`
- `market_context_high->unknown_4h` score `130.8284` n `233` status `ready` deltaP `5.8653` edge `10.8722` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.3623` n `58` status `ready` deltaP `9.2988` edge `7.9682` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.3623` n `58` status `ready` deltaP `9.2988` edge `7.9682` maxDD `0.0`
- `news_risk_high->unknown_1h` score `14.0202` n `74` status `ready` deltaP `-6.2024` edge `1.2373` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1911` n `58` status `ready` deltaP `35.6819` edge `0.0492` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1911` n `58` status `ready` deltaP `35.6819` edge `0.0492` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0085` n `74` status `ready` deltaP `26.0076` edge `0.3124` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8964` n `74` status `ready` deltaP `19.265` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.3078` n `58` status `ready` deltaP `13.3936` edge `0.0036` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3078` n `58` status `ready` deltaP `13.3936` edge `0.0036` maxDD `-0.2748`
- `news_risk_high->metal_4h` score `0.2456` n `74` status `ready` deltaP `12.088` edge `-0.0169` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.2179` n `74` status `ready` deltaP `17.7686` edge `-0.0592` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0205` n `74` status `ready` deltaP `4.0743` edge `-0.0062` maxDD `-0.221`
- `market_context_high->fx_24h` score `-0.0971` n `211` status `ready` deltaP `13.6277` edge `0.0171` maxDD `-1.9499`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
