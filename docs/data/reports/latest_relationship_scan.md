# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T05:37:26.311886+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.66` n `53` status `ready` deltaP `60.6227` edge `7.4756` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.5645` n `53` status `ready` deltaP `56.038` edge `5.9706` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.2371` n `53` status `ready` deltaP `46.6793` edge `1.5591` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0853` n `53` status `ready` deltaP `35.4378` edge `1.1674` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7625` n `53` status `ready` deltaP `31.8943` edge `0.8472` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.089` n `53` status `ready` deltaP `51.7249` edge `0.1768` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.4966` n `53` status `ready` deltaP `32.2226` edge `0.2936` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.7958` n `53` status `ready` deltaP `42.0703` edge `0.0601` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1063` n `53` status `ready` deltaP `35.8948` edge `0.0238` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0746` n `53` status `ready` deltaP `37.802` edge `0.0225` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9514` n `53` status `ready` deltaP `11.6936` edge `0.2964` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4762` n `53` status `ready` deltaP `5.0757` edge `0.1855` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.2118` n `53` status `ready` deltaP `16.8145` edge `0.0158` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1752` n `53` status `ready` deltaP `18.9744` edge `0.0064` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.269` n `53` status `ready` deltaP `2.6778` edge `0.0633` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2731` n `53` status `ready` deltaP `1.2739` edge `0.0` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.7022` n `53` status `ready` deltaP `-6.0643` edge `-0.0033` maxDD `-0.7041`
- `news_risk_high->equity_1h` score `-0.7052` n `53` status `ready` deltaP `-1.9009` edge `0.0116` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-1.0256` n `53` status `ready` deltaP `-1.6056` edge `0.0184` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
