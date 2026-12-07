# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T17:37:34.711133+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6132`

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

- `news_risk_high->crypto_major_24h` score `89.2041` n `53` status `ready` deltaP `55.8897` edge `7.3025` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.4013` n `53` status `ready` deltaP `58.2285` edge `5.9424` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `27.1744` n `32` status `ready` deltaP `54.7256` edge `1.8997` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `22.59` n `32` status `ready` deltaP `49.6951` edge `1.5512` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.7663` n `53` status `ready` deltaP `43.1243` edge `1.3769` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6218` n `53` status `ready` deltaP `32.0841` edge `1.0678` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0219` n `53` status `ready` deltaP `30.8272` edge `0.7926` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.7216` n `32` status `ready` deltaP `21.0142` edge `0.4764` maxDD `-2.1754`
- `market_context_high->crypto_alt_1h` score `5.9545` n `32` status `ready` deltaP `21.4446` edge `0.3994` maxDD `-1.6927`
- `news_risk_high->index_24h` score `5.1268` n `53` status `ready` deltaP `44.3625` edge `0.1457` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.878` n `32` status `ready` deltaP `22.3323` edge `0.31` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2173` n `53` status `ready` deltaP `38.2594` edge `0.0373` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.982` n `53` status `ready` deltaP `36.735` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7522` n `53` status `ready` deltaP `11.993` edge `0.2778` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.7389` n `53` status `ready` deltaP `24.0009` edge `0.1186` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.559` n `53` status `ready` deltaP `32.4882` edge `0.0009` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.6209` n `53` status `ready` deltaP `3.2875` edge `0.1719` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.4041` n `53` status `ready` deltaP `5.5248` edge `0.1765` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2787` n `53` status `ready` deltaP `20.1939` edge `0.0069` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.1076` n `32` status `ready` deltaP `17.4543` edge `0.0071` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
