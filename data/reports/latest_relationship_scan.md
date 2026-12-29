# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T12:37:28.626808+00:00`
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

- `news_risk_high->unknown_24h` score `419.1524` n `74` status `ready` deltaP `0.8651` edge `34.9236` maxDD `0.0`
- `market_context_high->unknown_24h` score `346.3424` n `221` status `ready` deltaP `0.8651` edge `28.8561` maxDD `0.0`
- `risk_on_high->unknown_24h` score `328.1576` n `58` status `ready` deltaP `0.8651` edge `27.3407` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `328.1576` n `58` status `ready` deltaP `0.8651` edge `27.3407` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.5181` n `233` status `ready` deltaP `4.9506` edge `10.7691` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `95.0519` n `58` status `ready` deltaP `8.3841` edge `7.8651` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `95.0519` n `58` status `ready` deltaP `8.3841` edge `7.8651` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.7359` n `74` status `ready` deltaP `-6.9509` edge `1.2186` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2031` n `58` status `ready` deltaP `35.6819` edge `0.0502` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2031` n `58` status `ready` deltaP `35.6819` edge `0.0502` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0186` n `74` status `ready` deltaP `26.0076` edge `0.3137` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.866` n `74` status `ready` deltaP `18.9601` edge `0.0037` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6593` n `74` status `ready` deltaP `11.8587` edge `0.0017` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.288` n `58` status `ready` deltaP `13.0887` edge `0.0031` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.288` n `58` status `ready` deltaP `13.0887` edge `0.0031` maxDD `-0.2748`
- `news_risk_high->metal_4h` score `0.2492` n `74` status `ready` deltaP `12.088` edge `-0.0166` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.1735` n `74` status `ready` deltaP `17.7686` edge `-0.0629` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0073` n `74` status `ready` deltaP `4.224` edge `-0.0055` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1234` n `58` status `ready` deltaP `4.4962` edge `0.0016` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1234` n `58` status `ready` deltaP `4.4962` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
