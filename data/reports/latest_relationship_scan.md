# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T18:37:30.750233+00:00`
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

- `market_context_high->unknown_24h` score `463.6487` n `31` status `ready` deltaP `2.0833` edge `38.6235` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.5687` n `33` status `ready` deltaP `1.6953` edge `29.0466` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `64.6286` n `49` status `ready` deltaP `44.9193` edge `5.1979` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `50.0976` n `49` status `ready` deltaP `37.5` edge `3.9248` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1282` n `31` status `ready` deltaP `45.3125` edge `2.2086` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.0047` n `33` status `ready` deltaP `46.226` edge `1.3033` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.8895` n `49` status `ready` deltaP `39.1901` edge `1.1634` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.1668` n `49` status `ready` deltaP `31.8784` edge `0.9382` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.7713` n `49` status `ready` deltaP `1.2678` edge `1.0712` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `11.396` n `31` status `ready` deltaP `34.2742` edge `0.7282` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `9.2965` n `49` status `ready` deltaP `28.2198` edge `0.6662` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.2955` n `49` status `ready` deltaP `64.105` edge `0.3515` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.461` n `33` status `ready` deltaP `24.3856` edge `0.5099` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.7634` n `49` status `ready` deltaP `33.8861` edge `0.3033` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.419` n `49` status `ready` deltaP `43.92` edge `0.173` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.291` n `49` status `ready` deltaP `45.4704` edge `0.0734` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7376` n `33` status `ready` deltaP `11.654` edge `0.264` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4349` n `31` status `ready` deltaP `26.2768` edge `0.1498` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8196` n `31` status `ready` deltaP `14.5329` edge `0.1851` maxDD `-1.0949`
- `market_context_high->crypto_major_24h` score `2.6445` n `31` status `ready` deltaP `15.5578` edge `0.3633` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
