# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T21:52:30.689450+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5961`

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

- `news_risk_high->crypto_major_24h` score `91.3621` n `53` status `ready` deltaP `57.7994` edge `7.4696` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.2418` n `53` status `ready` deltaP `45.5549` edge `5.7636` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.8583` n `53` status `ready` deltaP `39.9993` edge `1.1554` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.367` n `53` status `ready` deltaP `32.9987` edge `1.1238` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1551` n `53` status `ready` deltaP `29.9126` edge `0.8098` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5093` n `53` status `ready` deltaP `40.1467` edge `0.4085` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.6739` n `53` status `ready` deltaP `47.6611` edge `0.1693` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.1205` n `53` status `ready` deltaP `41.3424` edge `0.072` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.9006` n `53` status `ready` deltaP `41.4606` edge `0.0729` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9055` n `53` status `ready` deltaP `35.9728` edge `0.0206` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8711` n `53` status `ready` deltaP `11.3942` edge `0.2917` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5001` n `53` status `ready` deltaP `5.8242` edge `0.1825` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3627` n `53` status `ready` deltaP `21.1085` edge `0.0078` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3005` n `53` status `ready` deltaP `17.4133` edge `0.0192` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.1759` n `53` status `ready` deltaP `5.2692` edge `0.1216` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1844` n `53` status `ready` deltaP `2.1721` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3887` n `53` status `ready` deltaP `-0.4039` edge `0.028` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6399` n `53` status `ready` deltaP `-5.0164` edge `-0.0023` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3727` n `53` status `ready` deltaP `-6.3614` edge `0.0056` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
