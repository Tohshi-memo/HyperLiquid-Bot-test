# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T02:37:24.677677+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `90.5005` n `53` status `ready` deltaP `55.3689` edge `7.414` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.7037` n `53` status `ready` deltaP `43.2979` edge `5.7338` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.7267` n `53` status `ready` deltaP `38.6104` edge `1.1537` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6001` n `53` status `ready` deltaP `34.2183` edge `1.1351` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3933` n `53` status `ready` deltaP `31.2845` edge `0.8205` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4426` n `53` status `ready` deltaP `39.9731` edge `0.4041` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4159` n `53` status `ready` deltaP `45.2306` edge `0.164` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.856` n `53` status `ready` deltaP `44.641` edge `0.1113` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1363` n `53` status `ready` deltaP `43.7472` edge `0.0773` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8555` n `53` status `ready` deltaP `11.3942` edge `0.2904` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7459` n `53` status `ready` deltaP `34.1435` edge `0.0195` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.4881` n `53` status `ready` deltaP `5.8242` edge `0.1815` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4805` n `53` status `ready` deltaP `22.1756` edge `0.0105` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.4203` n `53` status `ready` deltaP `18.7606` edge `0.0202` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9555` n `53` status `ready` deltaP `4.6595` edge `0.1073` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1133` n `53` status `ready` deltaP `4.7763` edge `0.0045` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2922` n `53` status `ready` deltaP `0.9745` edge `0.0004` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4007` n `53` status `ready` deltaP `-0.1045` edge `0.025` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6469` n `53` status `ready` deltaP `-5.1661` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.6058` n `53` status `ready` deltaP `-9.66` edge `-0.0023` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
