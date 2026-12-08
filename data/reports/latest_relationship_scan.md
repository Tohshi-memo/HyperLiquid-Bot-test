# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T15:52:33.227513+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.9057` n `53` status `ready` deltaP `59.9294` edge `7.5007` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.4219` n `53` status `ready` deltaP `49.6256` edge `5.8348` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.1538` n `53` status `ready` deltaP `43.733` edge `1.3218` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8997` n `53` status `ready` deltaP `34.828` edge `1.156` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5655` n `53` status `ready` deltaP `31.7419` edge `0.8318` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4042` n `53` status `ready` deltaP `39.3283` edge `0.4052` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9239` n `53` status `ready` deltaP `49.9918` edge `0.1746` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9358` n `53` status `ready` deltaP `41.7655` edge `0.0738` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.4093` n `53` status `ready` deltaP `37.6279` edge `0.0375` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0714` n `53` status `ready` deltaP `12.1427` edge `0.3034` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.0394` n `53` status `ready` deltaP `37.4972` edge `0.0216` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5853` n `53` status `ready` deltaP `5.8242` edge `0.1896` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3637` n `53` status `ready` deltaP `20.9561` edge `0.0089` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.3581` n `53` status `ready` deltaP `6.0314` edge `0.1317` maxDD `-1.3657`
- `news_risk_high->commodity_1h` score `1.3508` n `53` status `ready` deltaP `17.8624` edge `0.0204` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.0918` n `53` status `ready` deltaP `4.4769` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2108` n `53` status `ready` deltaP `1.8727` edge `0.0012` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2831` n `53` status `ready` deltaP `0.0452` edge `0.0338` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6306` n `53` status `ready` deltaP `-4.8667` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1241` n `53` status `ready` deltaP `-2.6455` edge `0.0127` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
