# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T08:52:26.860930+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `92.104` n `53` status `ready` deltaP `60.6227` edge `7.5126` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.0134` n `53` status `ready` deltaP `53.785` edge `5.9397` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.5663` n `53` status `ready` deltaP `46.6793` edge `1.5032` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0553` n `53` status `ready` deltaP `35.4378` edge `1.1649` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6101` n `53` status `ready` deltaP `31.8943` edge `0.8345` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.2156` n `53` status `ready` deltaP `34.4756` edge `0.3385` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.0926` n `53` status `ready` deltaP `51.7249` edge `0.1771` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.6526` n `53` status `ready` deltaP `40.8508` edge `0.0563` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1418` n `53` status `ready` deltaP `36.0681` edge `0.0256` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.077` n `53` status `ready` deltaP `37.802` edge `0.0227` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9874` n `53` status `ready` deltaP `11.993` edge `0.2974` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4258` n `53` status `ready` deltaP `4.926` edge `0.1823` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3497` n `53` status `ready` deltaP `20.3463` edge `0.0118` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1519` n `53` status `ready` deltaP `16.3654` edge `0.0138` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.419` n `53` status `ready` deltaP `2.6778` edge `0.0758` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1685` n `53` status `ready` deltaP `5.3751` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1808` n `53` status `ready` deltaP `2.1721` edge `0.0017` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6848` n `53` status `ready` deltaP `-1.7512` edge `0.0123` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6952` n `53` status `ready` deltaP `-5.9146` edge `-0.0034` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0811` n `53` status `ready` deltaP `-2.2989` edge `0.0159` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
