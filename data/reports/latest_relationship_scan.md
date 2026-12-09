# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T02:22:27.563389+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.5137` n `53` status `ready` deltaP `55.3689` edge `7.4151` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.6893` n `53` status `ready` deltaP `43.2979` edge `5.7326` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.6613` n `53` status `ready` deltaP `38.4368` edge `1.1494` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.5651` n `53` status `ready` deltaP `34.0658` edge `1.1332` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3753` n `53` status `ready` deltaP `31.2845` edge `0.819` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4625` n `53` status `ready` deltaP `40.1467` edge `0.4046` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.3996` n `53` status `ready` deltaP `45.057` edge `0.1638` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.8037` n `53` status `ready` deltaP `44.4674` edge `0.1081` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1217` n `53` status `ready` deltaP `43.5947` edge `0.0771` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8483` n `53` status `ready` deltaP `11.3942` edge `0.2898` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7593` n `53` status `ready` deltaP `34.2959` edge `0.0196` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.4833` n `53` status `ready` deltaP `5.8242` edge `0.1811` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4599` n `53` status `ready` deltaP `22.0231` edge `0.0098` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.4071` n `53` status `ready` deltaP `18.6109` edge `0.0201` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9567` n `53` status `ready` deltaP `4.6595` edge `0.1074` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1133` n `53` status `ready` deltaP `4.7763` edge `0.0045` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2922` n `53` status `ready` deltaP `0.9745` edge `0.0004` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3887` n `53` status `ready` deltaP `-0.1045` edge `0.026` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6462` n `53` status `ready` deltaP `-5.1661` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.5929` n `53` status `ready` deltaP `-9.4864` edge `-0.0018` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
