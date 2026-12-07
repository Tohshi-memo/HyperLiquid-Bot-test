# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T17:52:47.994502+00:00`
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

- `news_risk_high->crypto_major_24h` score `89.2876` n `53` status `ready` deltaP `56.0633` edge `7.3083` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.4613` n `53` status `ready` deltaP `58.2285` edge `5.9474` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `27.681` n `31` status `ready` deltaP `54.878` edge `1.9409` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `22.9754` n `31` status `ready` deltaP `49.8476` edge `1.5823` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9217` n `53` status `ready` deltaP `43.2979` edge `1.3887` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.64` n `53` status `ready` deltaP `32.2365` edge `1.0683` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0425` n `53` status `ready` deltaP `30.9797` edge `0.7933` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `7.2179` n `31` status `ready` deltaP `22.9814` edge `0.4972` maxDD `-1.9134`
- `market_context_high->crypto_alt_1h` score `5.9878` n `31` status `ready` deltaP `20.4365` edge `0.4089` maxDD `-1.6927`
- `market_context_high->equity_4h` score `5.1931` n `31` status `ready` deltaP `24.6508` edge `0.3208` maxDD `-1.8569`
- `news_risk_high->index_24h` score `5.1527` n `53` status `ready` deltaP `44.5361` edge `0.1467` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.2221` n `53` status `ready` deltaP `38.2594` edge `0.0377` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9942` n `53` status `ready` deltaP `36.8874` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->commodity_24h` score `2.7863` n `53` status `ready` deltaP `24.1745` edge `0.1214` maxDD `-0.6961`
- `news_risk_high->crypto_major_1h` score `2.733` n `53` status `ready` deltaP `11.8433` edge `0.2772` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.5686` n `53` status `ready` deltaP `32.4882` edge `0.0017` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.6365` n `53` status `ready` deltaP `3.2875` edge `0.1732` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.4041` n `53` status `ready` deltaP `5.5248` edge `0.1765` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2799` n `53` status `ready` deltaP `20.1939` edge `0.007` maxDD `-0.1305`
- `market_context_high->index_4h` score `1.1095` n `31` status `ready` deltaP `11.1379` edge `0.037` maxDD `-0.1704`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
