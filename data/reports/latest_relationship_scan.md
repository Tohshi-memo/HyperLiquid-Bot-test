# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T03:22:30.019820+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5903`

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

- `news_risk_high->crypto_major_24h` score `90.7927` n `49` status `ready` deltaP `52.9018` edge `7.4548` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.6505` n `49` status `ready` deltaP `56.3776` edge `5.9755` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.5847` n `49` status `ready` deltaP `37.5851` edge `1.1487` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2849` n `53` status `ready` deltaP `35.4378` edge `1.1007` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3743` n `53` status `ready` deltaP `32.3516` edge `0.8118` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.556` n `49` status `ready` deltaP `39.927` edge `0.1277` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3531` n `53` status `ready` deltaP `39.3264` edge `0.0415` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2448` n `53` status `ready` deltaP `39.4789` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7391` n `53` status `ready` deltaP `11.5439` edge `0.2797` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.6149` n `49` status `ready` deltaP `31.987` edge `0.0089` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.1944` n `49` status `ready` deltaP `22.2505` edge `0.0849` maxDD `-0.6961`
- `news_risk_high->metal_4h` score `1.3579` n `53` status `ready` deltaP `21.1085` edge `0.0074` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3418` n `53` status `ready` deltaP `4.926` edge `0.1753` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8236` n `53` status `ready` deltaP `12.7726` edge `0.0104` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.287` n `53` status `ready` deltaP `6.7224` edge `0.006` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `0.2733` n `53` status `ready` deltaP `-0.5235` edge `0.085` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.1736` n `53` status `ready` deltaP `2.3218` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6056` n `53` status `ready` deltaP `-1.7512` edge `0.0189` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7746` n `53` status `ready` deltaP `-7.2619` edge `-0.0046` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2979` n `49` status `ready` deltaP `-8.8365` edge `0.0112` maxDD `-1.1618`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
