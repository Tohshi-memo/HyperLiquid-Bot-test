# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T02:07:25.903527+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5891`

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

- `news_risk_high->crypto_major_24h` score `90.9496` n `44` status `ready` deltaP `51.2784` edge `7.4787` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.5384` n `44` status `ready` deltaP `55.6818` edge `5.9708` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.4896` n `44` status `ready` deltaP `37.1212` edge `1.2272` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3907` n `53` status `ready` deltaP `35.5902` edge `1.1085` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4681` n `53` status `ready` deltaP `32.5041` edge `0.8186` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.4914` n `44` status `ready` deltaP `38.9994` edge `0.1285` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3591` n `53` status `ready` deltaP `39.3264` edge `0.042` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2617` n `53` status `ready` deltaP `39.6313` edge `0.0259` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.8998` n `44` status `ready` deltaP `32.6231` edge `0.0284` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.7823` n `53` status `ready` deltaP `11.5439` edge `0.2833` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.8093` n `44` status `ready` deltaP `19.1761` edge `0.0733` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.403` n `53` status `ready` deltaP `5.2254` edge `0.1784` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3141` n `53` status `ready` deltaP `20.6512` edge `0.0068` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8212` n `53` status `ready` deltaP `12.7726` edge `0.0102` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3397` n `53` status `ready` deltaP `7.3212` edge `0.0064` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `0.0347` n `53` status `ready` deltaP `-1.2857` edge `0.0702` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.188` n `53` status `ready` deltaP `2.1721` edge `0.0011` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6752` n `53` status `ready` deltaP `-2.0506` edge `0.0151` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7918` n `53` status `ready` deltaP `-7.5613` edge `-0.0048` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-0.815` n `44` status `ready` deltaP `-4.1983` edge `0.0175` maxDD `-0.8528`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
