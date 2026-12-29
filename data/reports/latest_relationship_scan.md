# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T04:52:30.793304+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12594`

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

- `market_context_high->unknown_24h` score `480.7135` n `191` status `ready` deltaP `0.8636` edge `40.0537` maxDD `0.0`
- `news_risk_high->unknown_24h` score `455.8195` n `74` status `ready` deltaP `0.8636` edge `37.9792` maxDD `0.0`
- `risk_on_high->unknown_24h` score `364.8247` n `58` status `ready` deltaP `0.8636` edge `30.3963` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `364.8247` n `58` status `ready` deltaP `0.8636` edge `30.3963` maxDD `0.0`
- `market_context_high->unknown_4h` score `133.3484` n `233` status `ready` deltaP `6.7644` edge `11.0762` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.8822` n `58` status `ready` deltaP `10.1979` edge `8.1722` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.8822` n `58` status `ready` deltaP `10.1979` edge `8.1722` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.6137` n `74` status `ready` deltaP `-6.0527` edge `0.8691` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.053` n `58` status `ready` deltaP `34.3904` edge `0.0463` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.053` n `58` status `ready` deltaP `34.3904` edge `0.0463` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6898` n `74` status `ready` deltaP `23.2693` edge `0.2898` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.7198` n `74` status `ready` deltaP `17.3578` edge `0.0022` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.67` n `74` status `ready` deltaP `12.0084` edge `0.0016` maxDD `-0.0655`
- `news_risk_high->metal_24h` score `0.6112` n `74` status `ready` deltaP `20.1349` edge `-0.0422` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.5996` n `191` status `ready` deltaP `19.2343` edge `0.0265` maxDD `-1.0474`
- `news_risk_high->metal_4h` score `0.5965` n `74` status `ready` deltaP `15.0788` edge `-0.0076` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.193` n `58` status `ready` deltaP `11.4864` edge `0.0016` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.193` n `58` status `ready` deltaP `11.4864` edge `0.0016` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0285` n `74` status `ready` deltaP `4.6731` edge `-0.0039` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1164` n `58` status `ready` deltaP `4.6459` edge `0.0015` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
