# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T22:07:55.656320+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12086`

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

- `news_risk_high->unknown_24h` score `1018.7315` n `33` status `ready` deltaP `7.799` edge `84.8423` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.3437` n `74` status `ready` deltaP `-3.2084` edge `1.7443` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.5658` n `33` status `ready` deltaP `43.4221` edge `0.109` maxDD `-0.4401`
- `market_context_high->equity_24h` score `3.8146` n `104` status `ready` deltaP `20.3739` edge `0.4905` maxDD `-17.009`
- `news_risk_high->metal_24h` score `3.0232` n `33` status `ready` deltaP `40.8172` edge `-0.0156` maxDD `-0.0331`
- `news_risk_high->fx_24h` score `2.553` n `33` status `ready` deltaP `32.4248` edge `0.0219` maxDD `-0.0254`
- `market_context_high->index_24h` score `1.7846` n `104` status `ready` deltaP `25.21` edge `0.042` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.2899` n `74` status `ready` deltaP `22.6063` edge `0.0` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.2765` n `104` status `ready` deltaP `16.9244` edge `0.093` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7745` n `74` status `ready` deltaP `17.7406` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2204` n `74` status `ready` deltaP `5.8505` edge `0.0313` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2702` n `74` status `ready` deltaP `-0.9063` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_1h` score `-0.3117` n `125` status `ready` deltaP `4.5964` edge `0.0011` maxDD `-0.7365`
- `market_context_high->metal_1h` score `-0.5983` n `125` status `ready` deltaP `3.3054` edge `0.0068` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.6115` n `74` status `ready` deltaP `2.7068` edge `-0.0014` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.6743` n `115` status `ready` deltaP `-0.1299` edge `0.0116` maxDD `-0.7751`
- `market_context_high->commodity_4h` score `-0.7016` n `115` status `ready` deltaP `6.82` edge `-0.0045` maxDD `-2.8067`
- `news_risk_high->crypto_alt_4h` score `-0.8126` n `74` status `ready` deltaP `13.0974` edge `0.0463` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
