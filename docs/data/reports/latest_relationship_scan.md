# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T19:37:39.919502+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `464.4539` n `31` status `ready` deltaP `2.0833` edge `38.6906` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.2899` n `33` status `ready` deltaP `1.3904` edge `29.0254` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `63.9566` n `49` status `ready` deltaP `44.9193` edge `5.1419` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `49.3452` n `49` status `ready` deltaP `37.5` edge `3.8621` maxDD `0.0`
- `market_context_high->equity_24h` score `29.9521` n `31` status `ready` deltaP `44.7917` edge `2.1974` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `18.4483` n `33` status `ready` deltaP `45.6162` edge `1.261` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.7135` n `49` status `ready` deltaP `38.6693` edge `1.1522` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `12.6346` n `49` status `ready` deltaP `0.8187` edge `1.0628` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `12.6104` n `49` status `ready` deltaP `31.2686` edge `0.8959` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `10.6436` n `31` status `ready` deltaP `34.2742` edge `0.6655` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.2907` n `49` status `ready` deltaP `64.105` edge `0.3511` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `8.7329` n `49` status `ready` deltaP `27.6101` edge `0.6233` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `6.8974` n `33` status `ready` deltaP `23.7759` edge `0.467` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.863` n `49` status `ready` deltaP `33.8861` edge `0.3116` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3503` n `49` status `ready` deltaP `43.2256` edge `0.1719` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2352` n `49` status `ready` deltaP `45.0131` edge `0.0718` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7352` n `33` status `ready` deltaP `11.8037` edge `0.2628` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3662` n `31` status `ready` deltaP `25.5824` edge `0.1487` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8148` n `31` status `ready` deltaP `14.5329` edge `0.1847` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.6472` n `49` status `ready` deltaP `32.9704` edge `0.0189` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
