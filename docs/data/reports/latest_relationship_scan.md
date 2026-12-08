# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T20:07:32.184433+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.6483` n `53` status `ready` deltaP `58.8411` edge `7.4865` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.5623` n `53` status `ready` deltaP `46.7702` edge `5.7822` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.4089` n `53` status `ready` deltaP `40.8674` edge `1.1955` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7535` n `53` status `ready` deltaP `34.0658` edge `1.1489` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4625` n `53` status `ready` deltaP `30.9797` edge `0.8283` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5189` n `53` status `ready` deltaP `40.1467` edge `0.4093` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.7709` n `53` status `ready` deltaP `48.5292` edge `0.1716` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9128` n `53` status `ready` deltaP `41.613` edge `0.0729` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.8805` n `53` status `ready` deltaP `40.1271` edge `0.0601` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `2.9822` n `53` status `ready` deltaP `36.8874` edge `0.0209` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9166` n `53` status `ready` deltaP `11.6936` edge `0.2935` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5421` n `53` status `ready` deltaP `5.9739` edge `0.185` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4281` n `53` status `ready` deltaP `21.5658` edge `0.0102` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.4195` n `53` status `ready` deltaP `6.1839` edge `0.1358` maxDD `-1.3657`
- `news_risk_high->commodity_1h` score `1.2981` n `53` status `ready` deltaP `17.4133` edge `0.019` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1832` n `53` status `ready` deltaP `2.1721` edge `0.0015` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3131` n `53` status `ready` deltaP `-0.1045` edge `0.0323` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6306` n `53` status `ready` deltaP `-4.8667` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2908` n `53` status `ready` deltaP `-5.1461` edge `0.008` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
