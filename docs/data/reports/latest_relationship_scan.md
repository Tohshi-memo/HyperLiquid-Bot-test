# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T13:07:33.800173+00:00`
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

- `news_risk_high->unknown_24h` score `413.1896` n `74` status `ready` deltaP `0.8651` edge `34.4267` maxDD `0.0`
- `market_context_high->unknown_24h` score `344.192` n `223` status `ready` deltaP `0.8651` edge `28.6769` maxDD `0.0`
- `risk_on_high->unknown_24h` score `322.1948` n `58` status `ready` deltaP `0.8651` edge `26.8438` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `322.1948` n `58` status `ready` deltaP `0.8651` edge `26.8438` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.4361` n `233` status `ready` deltaP `4.6458` edge `10.7643` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `94.9699` n `58` status `ready` deltaP `8.0793` edge `7.8603` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `94.9699` n `58` status `ready` deltaP `8.0793` edge `7.8603` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.7155` n `74` status `ready` deltaP `-6.9509` edge `1.2169` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2055` n `58` status `ready` deltaP `35.6819` edge `0.0504` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2055` n `58` status `ready` deltaP `35.6819` edge `0.0504` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0171` n `74` status `ready` deltaP `26.0076` edge `0.3135` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8672` n `74` status `ready` deltaP `18.9601` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.294` n `74` status `ready` deltaP `12.3929` edge `-0.0149` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.2888` n `58` status `ready` deltaP `13.0887` edge `0.0032` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2888` n `58` status `ready` deltaP `13.0887` edge `0.0032` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1711` n `74` status `ready` deltaP `17.7686` edge `-0.0631` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0057` n `74` status `ready` deltaP `4.224` edge `-0.0053` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
