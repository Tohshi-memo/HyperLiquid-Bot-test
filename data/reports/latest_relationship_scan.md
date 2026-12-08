# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T14:37:29.962915+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.8493` n `53` status `ready` deltaP `59.9294` edge `7.496` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.548` n `53` status `ready` deltaP `49.9722` edge `5.843` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.4784` n `53` status `ready` deltaP `43.9063` edge `1.3477` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6697` n `53` status `ready` deltaP `34.2183` edge `1.1409` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3461` n `53` status `ready` deltaP `30.9797` edge `0.8186` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.2725` n `53` status `ready` deltaP `38.4618` edge `0.4` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9263` n `53` status `ready` deltaP `49.9918` edge `0.1748` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9358` n `53` status `ready` deltaP `41.7655` edge `0.0738` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.2608` n `53` status `ready` deltaP `36.7614` edge `0.0309` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0004` n `53` status `ready` deltaP `37.0398` edge `0.0214` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9226` n `53` status `ready` deltaP `11.6936` edge `0.294` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.3982` n `53` status `ready` deltaP `5.0757` edge `0.179` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3345` n `53` status `ready` deltaP `20.6512` edge `0.0085` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3077` n `53` status `ready` deltaP `17.4133` edge `0.0198` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.0583` n `53` status `ready` deltaP `5.2692` edge `0.1118` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.105` n `53` status `ready` deltaP `4.6266` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1832` n `53` status `ready` deltaP `2.1721` edge `0.0015` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4762` n `53` status `ready` deltaP `-0.7033` edge `0.0227` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.668` n `53` status `ready` deltaP `-5.4655` edge `-0.0029` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1186` n `53` status `ready` deltaP `-2.6455` edge `0.0134` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
