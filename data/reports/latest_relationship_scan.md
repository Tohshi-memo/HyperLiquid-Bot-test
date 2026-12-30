# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T01:37:27.119934+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12734`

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

- `news_risk_high->unknown_24h` score `384.9561` n `74` status `ready` deltaP `0.8666` edge `32.0739` maxDD `0.0`
- `market_context_high->unknown_24h` score `344.4957` n `225` status `ready` deltaP `0.8666` edge `28.7022` maxDD `0.0`
- `risk_on_high->unknown_24h` score `316.8693` n `57` status `ready` deltaP `0.8666` edge `26.4` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `316.8693` n `57` status `ready` deltaP `0.8666` edge `26.4` maxDD `0.0`
- `risk_on_high->unknown_4h` score `112.78` n `57` status `ready` deltaP `7.7744` edge `9.3465` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `112.78` n `57` status `ready` deltaP `7.7744` edge `9.3465` maxDD `0.0`
- `market_context_high->unknown_4h` score `92.5423` n `260` status `ready` deltaP `3.5436` edge `7.7055` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `20.1043` n `74` status `ready` deltaP `-6.8012` edge `1.7483` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.5035` n `57` status `ready` deltaP `37.134` edge `0.0599` maxDD `-0.2402`
- `risk_on_and_context->fx_24h` score `3.5035` n `57` status `ready` deltaP `37.134` edge `0.0599` maxDD `-0.2402`
- `news_risk_high->commodity_24h` score `1.6189` n `74` status `ready` deltaP `25.1159` edge `0.2684` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.9946` n `74` status `ready` deltaP `23.3664` edge `-0.0318` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9168` n `74` status `ready` deltaP `19.265` edge `0.0059` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8317` n `74` status `ready` deltaP `16.2038` edge `0.0045` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.7252` n `74` status `ready` deltaP `12.6072` edge `0.0022` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.6485` n `57` status `ready` deltaP `14.4523` edge `0.0063` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.6485` n `57` status `ready` deltaP `14.4523` edge `0.0063` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.157` n `74` status `ready` deltaP `6.6192` edge `-0.0004` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0418` n `57` status `ready` deltaP `6.1824` edge `0.0027` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0418` n `57` status `ready` deltaP `6.1824` edge `0.0027` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
