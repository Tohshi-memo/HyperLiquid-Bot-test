# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T00:37:30.782273+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `524.3747` n `31` status `ready` deltaP `2.0833` edge `43.684` maxDD `0.0`
- `market_context_high->unknown_4h` score `366.7111` n `33` status `ready` deltaP `1.3904` edge `30.5605` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `67.122` n `47` status `ready` deltaP `48.5667` edge `5.3042` maxDD `-2.4246`
- `news_risk_high->unknown_1h` score `49.3206` n `47` status `ready` deltaP `2.599` edge `4.1081` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `48.9187` n `47` status `ready` deltaP `36.4583` edge `3.8335` maxDD `0.0`
- `market_context_high->equity_24h` score `29.1995` n `31` status `ready` deltaP `43.2292` edge `2.1451` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.3792` n `47` status `ready` deltaP `36.8462` edge `1.1365` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.0789` n `33` status `ready` deltaP `43.3296` edge `1.0788` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.6588` n `47` status `ready` deltaP `32.3689` edge `0.7947` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.9998` n `47` status `ready` deltaP `61.414` edge `0.3448` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.2755` n `31` status `ready` deltaP `33.2325` edge `0.4751` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `6.7409` n `47` status `ready` deltaP `37.3596` edge `0.3616` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.1997` n `47` status `ready` deltaP `25.6746` edge `0.4251` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4978` n `47` status `ready` deltaP `43.835` edge `0.1709` maxDD `-0.065`
- `news_risk_high->commodity_4h` score `4.6588` n `47` status `ready` deltaP `48.8129` edge `0.0768` maxDD `-0.1187`
- `market_context_high->crypto_alt_4h` score `4.5596` n `33` status `ready` deltaP `22.7088` edge `0.2793` maxDD `-2.0577`
- `market_context_high->index_24h` score `3.0207` n `31` status `ready` deltaP `22.2838` edge `0.1419` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.9566` n `33` status `ready` deltaP `10.157` edge `0.2089` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6136` n `47` status `ready` deltaP `32.8198` edge `0.0171` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4709` n `31` status `ready` deltaP `11.9288` edge `0.1734` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
