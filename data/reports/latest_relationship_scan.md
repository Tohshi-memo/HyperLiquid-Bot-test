# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T13:22:34.898747+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12475`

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

- `news_risk_high->unknown_24h` score `412.97` n `74` status `ready` deltaP `0.8651` edge `34.4084` maxDD `0.0`
- `market_context_high->unknown_24h` score `338.6804` n `224` status `ready` deltaP `0.8651` edge `28.2176` maxDD `0.0`
- `risk_on_high->unknown_24h` score `321.9752` n `58` status `ready` deltaP `0.8651` edge `26.8255` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `321.9752` n `58` status `ready` deltaP `0.8651` edge `26.8255` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.3819` n `233` status `ready` deltaP `4.4933` edge `10.7608` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `94.9157` n `58` status `ready` deltaP `7.9268` edge `7.8568` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `94.9157` n `58` status `ready` deltaP `7.9268` edge `7.8568` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.7191` n `74` status `ready` deltaP `-6.9509` edge `1.2172` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2067` n `58` status `ready` deltaP `35.6819` edge `0.0505` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2067` n `58` status `ready` deltaP `35.6819` edge `0.0505` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0186` n `74` status `ready` deltaP `26.0076` edge `0.3137` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.866` n `74` status `ready` deltaP `18.9601` edge `0.0037` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.3146` n `74` status `ready` deltaP `12.5453` edge `-0.0142` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.288` n `58` status `ready` deltaP `13.0887` edge `0.0031` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.288` n `58` status `ready` deltaP `13.0887` edge `0.0031` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1675` n `74` status `ready` deltaP `17.7686` edge `-0.0634` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0065` n `74` status `ready` deltaP `4.224` edge `-0.0054` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
