# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T02:07:37.289374+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12437`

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

- `risk_on_high->unknown_24h` score `420.0346` n `54` status `ready` deltaP `0.8681` edge `34.9971` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.0346` n `54` status `ready` deltaP `0.8681` edge `34.9971` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.127` n `74` status `ready` deltaP `0.8681` edge `34.5048` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.4842` n `229` status `ready` deltaP `0.8681` edge `26.6179` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.3684` n `54` status `ready` deltaP `6.5549` edge `10.237` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.3684` n `54` status `ready` deltaP `6.5549` edge `10.237` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.6041` n `239` status `ready` deltaP `2.3708` edge `4.5518` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.8325` n `83` status `ready` deltaP `-5.9537` edge `2.97` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.1372` n `54` status `ready` deltaP `52.2569` edge `0.093` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.1372` n `54` status `ready` deltaP `52.2569` edge `0.093` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.3111` n `74` status `ready` deltaP `40.2684` edge `0.1319` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.115` n `74` status `ready` deltaP `16.7887` edge `0.3893` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8157` n `74` status `ready` deltaP `25.0891` edge `0.2938` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1316` n `54` status `ready` deltaP `18.016` edge `0.0103` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1316` n `54` status `ready` deltaP `18.016` edge `0.0103` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.0459` n `83` status `ready` deltaP `16.4671` edge `0.0216` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5978` n `83` status `ready` deltaP `12.8147` edge `0.0148` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2423` n `83` status `ready` deltaP `8.7223` edge `0.0005` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1343` n `83` status `ready` deltaP `12.2373` edge `-0.0014` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0494` n `54` status `ready` deltaP `5.7995` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
