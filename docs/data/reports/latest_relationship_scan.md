# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T08:22:35.114159+00:00`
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

- `market_context_high->unknown_24h` score `431.5951` n `205` status `ready` deltaP `0.8636` edge `35.9605` maxDD `0.0`
- `news_risk_high->unknown_24h` score `430.5391` n `74` status `ready` deltaP `0.8636` edge `35.8725` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.5443` n `58` status `ready` deltaP `0.8636` edge `28.2896` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.5443` n `58` status `ready` deltaP `0.8636` edge `28.2896` maxDD `0.0`
- `market_context_high->unknown_4h` score `131.1162` n `233` status `ready` deltaP `6.6275` edge `10.8911` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.6501` n `58` status `ready` deltaP `10.061` edge `7.9871` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.6501` n `58` status `ready` deltaP `10.061` edge `7.9871` maxDD `0.0`
- `news_risk_high->unknown_1h` score `14.4354` n `74` status `ready` deltaP `-6.2024` edge `1.2719` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1437` n `58` status `ready` deltaP `35.254` edge `0.0481` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1437` n `58` status `ready` deltaP `35.254` edge `0.0481` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.9692` n `74` status `ready` deltaP `25.6873` edge `0.3095` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8964` n `74` status `ready` deltaP `19.265` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.3644` n `74` status `ready` deltaP `13.0026` edge `-0.0131` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.3078` n `58` status `ready` deltaP `13.3936` edge `0.0036` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3078` n `58` status `ready` deltaP `13.3936` edge `0.0036` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.2936` n `74` status `ready` deltaP `17.8896` edge `-0.0537` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.1685` n `205` status `ready` deltaP `15.1279` edge `0.0202` maxDD `-1.2278`
- `news_risk_high->metal_1h` score `-0.0065` n `74` status `ready` deltaP `4.224` edge `-0.0054` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
