# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T02:52:24.962852+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.1161` n `47` status `ready` deltaP `52.2939` edge `7.4858` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.7304` n `47` status `ready` deltaP `56.117` edge `5.9839` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.9632` n `47` status `ready` deltaP `37.4114` edge `1.1814` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3403` n `53` status `ready` deltaP `35.5902` edge `1.1043` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4237` n `53` status `ready` deltaP `32.5041` edge `0.8149` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.5306` n `47` status `ready` deltaP `39.5797` edge `0.1279` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3615` n `53` status `ready` deltaP `39.3264` edge `0.0422` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2581` n `53` status `ready` deltaP `39.6313` edge `0.0256` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7463` n `53` status `ready` deltaP `11.5439` edge `0.2803` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.6993` n `47` status `ready` deltaP `32.2473` edge `0.0142` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.0585` n `47` status `ready` deltaP `21.1215` edge `0.0811` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.367` n `53` status `ready` deltaP `5.0757` edge `0.1764` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3567` n `53` status `ready` deltaP `21.1085` edge `0.0073` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8224` n `53` status `ready` deltaP `12.7726` edge `0.0103` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3134` n `53` status `ready` deltaP `7.0218` edge `0.0062` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `0.1889` n `53` status `ready` deltaP `-0.8283` edge `0.08` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.1593` n `53` status `ready` deltaP `2.4715` edge `0.0015` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6368` n `53` status `ready` deltaP `-1.9009` edge `0.0173` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7832` n `53` status `ready` deltaP `-7.4116` edge `-0.0047` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1139` n `47` status `ready` deltaP `-7.0996` edge `0.0134` maxDD `-1.043`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
