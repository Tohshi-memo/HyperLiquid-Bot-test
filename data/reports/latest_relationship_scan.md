# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T16:52:34.869609+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `88.9369` n `53` status `ready` deltaP `55.3689` edge `7.2837` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.1641` n `53` status `ready` deltaP `57.7077` edge `5.9261` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.2301` n `33` status `ready` deltaP `51.5429` edge `1.8473` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.13` n `33` status `ready` deltaP `49.3902` edge `1.5149` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.3166` n `53` status `ready` deltaP `42.6035` edge `1.3429` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5892` n `53` status `ready` deltaP `31.9317` edge `1.0661` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9807` n `53` status `ready` deltaP `30.5223` edge `0.7912` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.0418` n `33` status `ready` deltaP `19.0256` edge `0.4447` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5646` n `33` status `ready` deltaP `19.3613` edge `0.382` maxDD `-1.7884`
- `news_risk_high->index_24h` score `5.0527` n `53` status `ready` deltaP `43.8417` edge `0.143` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.7874` n `33` status `ready` deltaP `22.8797` edge `0.2988` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2137` n `53` status `ready` deltaP `38.2594` edge `0.037` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0064` n `53` status `ready` deltaP `37.0398` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7354` n `53` status `ready` deltaP `11.993` edge `0.2764` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.5988` n `53` status `ready` deltaP `23.4801` edge `0.1104` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.5012` n `53` status `ready` deltaP `32.141` edge `-0.0016` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.545` n `53` status `ready` deltaP `2.9826` edge `0.1676` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3741` n `53` status `ready` deltaP `5.5248` edge `0.174` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2739` n `53` status `ready` deltaP `20.1939` edge `0.0065` maxDD `-0.1305`
- `market_context_high->fx_4h` score `0.9705` n `33` status `ready` deltaP `15.7705` edge `0.0069` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
