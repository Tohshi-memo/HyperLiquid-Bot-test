# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T09:22:51.299448+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8095`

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

- `news_risk_high->unknown_4h` score `897.682` n `39` status `ready` deltaP `10.4479` edge `74.7444` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `31.2618` n `39` status `ready` deltaP `6.0226` edge `2.5821` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.0218` n `32` status `ready` deltaP `25.5208` edge `-0.0129` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.907` n `39` status `ready` deltaP `14.1026` edge `0.0031` maxDD `-0.056`
- `news_risk_high->fx_4h` score `0.8446` n `39` status `ready` deltaP `20.7005` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.726` n `39` status `ready` deltaP `20.1181` edge `-0.0079` maxDD `-0.3182`
- `news_risk_high->crypto_major_4h` score `0.2695` n `39` status `ready` deltaP `14.2277` edge `-0.0113` maxDD `-2.2532`
- `news_risk_high->metal_4h` score `0.1227` n `39` status `ready` deltaP `5.8005` edge `0.0099` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `-0.206` n `94` status `ready` deltaP `3.0577` edge `0.0084` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.3078` n `39` status `ready` deltaP `-1.4318` edge `0.0004` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.4704` n `82` status `ready` deltaP `3.2012` edge `0.0193` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.4835` n `94` status `ready` deltaP `0.9141` edge `-0.0037` maxDD `-0.415`
- `market_context_high->metal_1h` score `-1.1219` n `94` status `ready` deltaP `-2.1277` edge `-0.004` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.1365` n `82` status `ready` deltaP `-6.25` edge `-0.0021` maxDD `-0.4881`
- `news_risk_high->commodity_1h` score `-1.2502` n `39` status `ready` deltaP `-15.3002` edge `-0.0055` maxDD `-0.222`
- `news_risk_high->index_4h` score `-1.3687` n `39` status `ready` deltaP `-19.2582` edge `-0.0155` maxDD `-0.1935`
- `market_context_high->index_1h` score `-1.4079` n `94` status `ready` deltaP `-9.0935` edge `-0.0062` maxDD `-0.3732`
- `market_context_high->fx_4h` score `-1.6766` n `82` status `ready` deltaP `-1.2195` edge `-0.0043` maxDD `-0.516`
- `market_context_high->crypto_alt_1h` score `-1.7238` n `94` status `ready` deltaP `0.7644` edge `-0.0464` maxDD `-4.8541`
- `news_risk_high->index_1h` score `-1.8208` n `39` status `ready` deltaP `-15.7493` edge `-0.0071` maxDD `-0.1713`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
