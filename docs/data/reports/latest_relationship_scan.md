# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T00:07:37.826072+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9082`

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

- `market_context_high->unknown_24h` score `518.0675` n `31` status `ready` deltaP `2.0833` edge `43.1584` maxDD `0.0`
- `market_context_high->unknown_4h` score `365.9179` n `33` status `ready` deltaP `1.3904` edge `30.4944` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `64.45` n `48` status `ready` deltaP `46.875` edge `5.1313` maxDD `-5.1708`
- `news_risk_high->crypto_alt_24h` score `47.9647` n `48` status `ready` deltaP `36.4583` edge `3.754` maxDD `0.0`
- `news_risk_high->unknown_1h` score `38.2446` n `48` status `ready` deltaP `0.7984` edge `3.1971` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.2643` n `31` status `ready` deltaP `43.2292` edge `2.1505` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.2291` n `48` status `ready` deltaP `36.9792` edge `1.1231` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.1849` n `33` status `ready` deltaP `43.6345` edge `1.0856` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.0014` n `48` status `ready` deltaP `30.9451` edge `0.754` maxDD `-2.4816`
- `news_risk_high->metal_24h` score `8.9938` n `48` status `ready` deltaP `61.4584` edge `0.344` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.2647` n `31` status `ready` deltaP `33.2325` edge `0.4742` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `6.5316` n `48` status `ready` deltaP `35.7639` edge `0.3548` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.2376` n `48` status `ready` deltaP `26.1179` edge `0.4253` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2767` n `48` status `ready` deltaP `42.1875` edge `0.1684` maxDD `-0.1271`
- `market_context_high->crypto_alt_4h` score `4.5524` n `33` status `ready` deltaP `22.7088` edge `0.2787` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.4879` n `48` status `ready` deltaP `46.9512` edge `0.0754` maxDD `-0.1536`
- `market_context_high->index_24h` score `3.0605` n `31` status `ready` deltaP `22.631` edge `0.1429` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `3.0286` n `33` status `ready` deltaP `10.4564` edge `0.2129` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6248` n `48` status `ready` deltaP `32.8252` edge `0.018` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4913` n `31` status `ready` deltaP `11.9288` edge `0.1751` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
